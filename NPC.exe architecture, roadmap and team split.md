# NPC.exe: architecture, roadmap and team split

Dec 14, 2026 · @kk

## At a glance

Two people can build NPC.exe in six hours if it runs as a live show on top of a strict game engine, not as three agents left to run free. The original plan has a strong concept and demo. It is thin on the three things that break live demos: TinyFish's concurrency limit, slow browser runs, and game state nobody can check.

The five changes that matter most:

1. **Plan for two browsers, not three.** TinyFish accounts start at 2 concurrent Agent runs. A scheduler queues the third character, who thinks out loud on screen while waiting. Ask the organizers whether hackathon keys get a higher limit.
2. **Land the agent on the right page first.** Open the site's own search results page (or a URL found with TinySearch, which is free), then let the agent pick and read one product. Runs get shorter, cheaper and less likely to be blocked.
3. **Make the engine event-sourced.** Every change is an appended event, and the game state is computed from the log. Receipts, life reports, crash recovery and an honest replay backup all come from the same log.
4. **Split the work by contract.** In the first 30 minutes, agree on shared TypeScript types and a fake event stream. The frontend never waits for the backend.
5. **Separate the judge's controls from the audience screen.** The projector shows `/stage`. A judge's phone opens `/control` for God Mode. The audience votes on `/vote` with a QR code.

One smaller change shapes the whole show: shrink the clock. One turn is one in-game day, and an 8 to 10 minute run is "one month of life". Rent day then means something, and the demo fits in the slot.

## System architecture

One Node server holds the only copy of the game state. Screens only display events, and TinyFish and the language model only bring back proposals and evidence.

&#91;embedded content: NPC.exe architecture · 3 screens, 1 server, 4 external services\]

Read it top to bottom inside the server: commands enter at the hub, become events in the engine, and the director turns them into model calls and browser runs. Only the live video skips the server and goes straight from TinyFish to the stage's iframe.

| Layer | Choice |
| --- | --- |
| Screens | React, Vite, Tailwind, Framer Motion, DiceBear pixel art, Howler.js |
| Server | Node with Express, TypeScript, zod, server-sent events |
| State | In-memory, rebuilt from an append-only JSONL file |
| Model | Gemini Flash or any fast model with JSON output, behind one adapter |
| Web | TinyFish Agent (`/run-sse`) and TinySearch, through `@tiny-fish/sdk` |

## The turn loop and data contracts

Each character runs the same eight-phase loop, and the engine, not the language model, writes every number. The model proposes. The engine checks, clamps and records.

1. **Plan.** The persona brain gets the persona card, balance, last six memories, a one-line self-story and the latest world event. It returns a goal: `thought`, `action`, `max_budget`, `site` (chosen from that persona's allowlist).
2. **Queue.** The director asks for a browser slot. If both are busy, the character shows a short "thinking" line (one cheap model call) and waits.
3. **Scout.** Build the site's search URL from the goal, or use TinySearch for experiences and courses that are not in a shop.
4. **Browse.** Start a TinyFish run on that URL with an output schema. The `STREAMING_URL` event goes to the stage as a live iframe.
5. **Verify.** Require a product name, a price, and a source URL whose host is on the allowlist. Check for captcha or block words. If it fails, retry once with the stealth profile, then the character passes.
6. **Decide.** The brain sees the verified item and the world *as it is now*. A world event that landed mid-browse is part of the decision.
7. **Apply.** The engine checks the balance, deducts the price once (keyed by `run_id`), adds the item, clamps stats to 0 to 100 and writes a diary line.
8. **Cool down.** A short pause of a few seconds so the audience can read the bubble, then the next turn.

God Mode does not cancel runs in flight. It adds a `WORLD_EVENT`, triggers an immediate one-line reaction from each character (model only, no browsing), and the next decide step sees the new world.

### Shared types (packages/shared)

One file both members import. Money is in integer cents so it never drifts.

```ts
export type CharId = 'chad' | 'zen' | 'kevin';
export type Phase = 'IDLE'|'PLANNING'|'QUEUED'|'SCOUTING'|'BROWSING'|'VERIFYING'|'DECIDING'|'COOLDOWN'|'OFFLINE';

export interface Item {
  name: string; priceCents: number; currency: string;
  sourceUrl: string; imageUrl?: string; runId: string;
  day: number; reason: string;
}

export interface Character {
  id: CharId; personaId: CharId;        // personaId changes on a swap; id never does
  cents: number; joy: number; stress: number; confidence: number;
  inventory: Item[]; memories: string[]; selfStory: string;
  phase: Phase; goal?: Goal;
  browser?: { runId: string; streamingUrl?: string; lastStep?: string };
}

export interface Goal { thought: string; action: string; maxBudgetCents: number; site: string }

export type EventKind =
  | 'SIM_STARTED' | 'DAY_TICK' | 'GOAL_SET' | 'RUN_QUEUED' | 'RUN_STARTED'
  | 'STREAM_URL' | 'RUN_STEP' | 'RUN_RESULT' | 'RUN_FAILED'
  | 'DECISION' | 'PURCHASE' | 'PASS' | 'STATS_CHANGED'
  | 'WORLD_EVENT' | 'REACTION' | 'PERSONA_SWAPPED' | 'DIARY'
  | 'SIM_PAUSED' | 'SIM_RESUMED' | 'SIM_ENDED' | 'VOTE';

export interface GameEvent { seq: number; at: number; kind: EventKind; char?: CharId; data: any }

export function reduce(state: GameState, e: GameEvent): GameState { /* pure, no I/O */ }
```

### Transport

- **Server to screens:** `GET /api/stream` (server-sent events). Each message is one `GameEvent`. Screens run the same `reduce()` locally, so they can never disagree with the server.
- **Screens to server:** `POST /api/cmd` with `{ type: 'START' | 'PAUSE' | 'RESUME' | 'INJECT' | 'END', event?: WorldEventId }` and an `x-pin` header. `POST /api/vote` takes `{ char }`, one vote per browser cookie.
- **Persistence:** append every event to `runs/<timestamp>.jsonl`. On restart, replay the file to rebuild state. Replay mode plays a saved file with its original timing.
- **Model output:** validate every model response with zod. On a parse failure, retry once with the error in the prompt, then fall back to a canned persona line and a `PASS`.

## TinyFish integration

Use the streaming endpoint for every character run, because it is the only one that returns the live browser URL. Keep each run short and aimed at one page.

| Concern | How to handle it |
| --- | --- |
| Endpoint | `POST https://agent.tinyfish.ai/v1/automation/run-sse` with the `X-API-Key` header, or `client.agent.stream()` from `@tiny-fish/sdk`. Events: `STARTED` (has `run_id`), `STREAMING_URL`, `PROGRESS` (has `purpose`, shown as the step caption), `HEARTBEAT`, `COMPLETE` (has `status` and `result`). |
| Live view | Put `streaming_url` in an iframe with `sandbox="allow-scripts allow-same-origin"`; the viewer needs JavaScript. The stream may stop working after the run ends, so keep the last step caption and the product image on screen afterwards. |
| Output | Send an `output_schema` with `product_name`, `price`, `currency`, `product_url`, `image_url`, `rating`, all as strings. A `number` price with a currency symbol is silently dropped, so parse the price on the server. |
| Run size | `agent_config.max_steps` around 20 (tune in testing). Add a 90-second timer that cancels the run with `POST /v1/runs/{id}/cancel`. |
| Validation | `COMPLETED` only means the agent stopped. Scan the result for "captcha", "blocked", "access denied", "unable". Require all three of name, price and allowlisted URL. |
| Blocked sites | First try the lite browser profile. On a block, retry once with the stealth profile and a proxy. Then mark the site red for the rest of the run. |
| Concurrency | A semaphore sized by `TF_CONCURRENCY` (default 2). Fair round-robin: the character who browsed least recently goes next. If the limit is raised, set it to 3 and all three run at once. |
| Guardrails | Append to every goal: "Read only. Do not add to cart, sign in, or type into any field except the site's search box. Stop on the product page and return JSON." Reject items whose name matches a blocklist (weapons, adult, drugs, medicine); the character passes instead. |
| Site allowlist | Three or four sites per persona, picked before the event because they load fast and do not block. Courses and gear for Chad, retreats and hobby supplies for Zen, novelty and gadget shops for Kevin. Prices in one currency (USD) to match the game money. |
| Cost | Agent runs are billed at $0.016 per step. At a 20-step cap, 3 characters and 10 turns each, one full run costs at most about $9.60. Budget for 5 to 8 runs of testing and rehearsal. |

### The runner, in outline

```ts
async function browse(char: CharId, goal: Goal): Promise<Verified | Failure> {
  await slots.acquire(char);                         // waits if both slots are busy
  try {
    const url = buildSearchUrl(goal.site, goal.action);
    for (const profile of ['lite', 'stealth'] as const) {
      const res = await runSse({ url, goal: goalText(goal), output_schema, profile,
        onStarted: id => emit('RUN_STARTED', char, { runId: id }),
        onStreamingUrl: u => emit('STREAM_URL', char, { url: u }),
        onProgress: p => emit('RUN_STEP', char, { text: p.purpose }),
        timeoutMs: 90_000 });                          // cancels the run when it fires
      const v = verify(res, goal);                     // name + price + allowlisted host, no block words
      if (v.ok) return v;
      if (!v.blocked) break;                           // stealth only helps with blocks
    }
    return { ok: false, reason: 'nothing usable' };
  } finally { slots.release(char); }
}
```

## Quality upgrades

Six upgrades are must-haves because each one removes a way the live demo can fail. The rest make the show sharper and are built in priority order once the gates below are passed.

| Priority | Upgrade | Why it raises quality | Time | Owner |
| --- | --- | --- | --- | --- |
| Must | Browser-slot scheduler | Works inside the 2-run limit. The waiting character thinks out loud, so no panel goes dead | 30 min | A |
| Must | Event log and replay mode | Crash recovery, receipts and life reports all read the same log. The backup run is a real replay, labelled REPLAY | 30 min | A |
| Must | Engine owns the numbers | Money in cents, one deduction per `run_id`, stats clamped. No double charges or negative balances on screen | 15 min | A |
| Must | Judge control on a phone | The projector stays clean, and a judge presses a real button in their hand | 30 min | B |
| Must | Site pre-flight script | One command tries every allowlisted site and marks it green or red. Run it 30 minutes before the demo | 20 min | A |
| Must | Safety guardrails | Read-only goal text, host allowlist and item blocklist. Kevin cannot land on something embarrassing in front of judges | 15 min | A |
| Should | Compressed clock | One turn is one in-game day. "Rent is due" and "one month of life" make sense, and the run fits the slot | 10 min | A |
| Should | Receipt cards | Product image, price, source link and "verified at" time. This is the moment that proves the web is real | 30 min | B |
| Should | Swap with an inventory review | After a swap, each character reviews its own inventory in the new voice with no browsing. The fog-machine line lands in seconds | 20 min | A |
| Should | QR audience vote | Live vote bars on the stage turn the ending into part of the show | 30 min | B |
| Should | Memory summary | The last six memories plus a one-line self-story keep prompts small and replies fast | 15 min | A |
| Nice | Characters react to each other | One model line when another character buys something. Cheap comedy with no browsing | 20 min | A |
| Nice | Announcer voice | The browser's built-in speech reads each world event aloud | 15 min | B |
| Nice | Rule-based achievements | Badges computed from the log, such as "spent 80% by day 3", so they are always true | 20 min | B |
| Nice | Shareable life report link | Each report has its own URL a judge can open after the demo | 20 min | B |

Drop from the original plan: the 30-minute run (too long for a two-minute slot), and letting the model set happiness directly (the engine should cap each change at plus or minus 30).

## Roadmap

The build has four gates, and a missed gate means cutting scope, not working later. The original solo schedule becomes two parallel lanes that meet at each gate.

### Before kickoff

Check the rules first: many hackathons allow planning but not code written in advance.

- Get TinyFish and model API keys working. Ask whether hackathon keys have a higher concurrency limit or extra credits.
- Test 3 or 4 sites per persona by hand: does the page load fast, show a USD price, and stay unblocked?
- Draft the three persona cards and the seven world-event rules as text.
- Pick portrait seeds, four or five sounds, and a retro font.
- Decide who is A and who is B, and who presents.

### The six-hour build

&#91;embedded content: 6-hour build · 2 lanes, 4 gates\]

If a gate slips by more than 15 minutes, move the lowest item in that phase to the cut list. Personality swap is the one stretch feature worth protecting, because the rehearsed demo moment depends on it.

### After the hackathon

If it does well, spend the first week on a hosted demo link, a 60-second video, and the synthetic-shopper pitch described under the demo plan.

## Task split

Member A owns everything behind `/api`. Member B owns everything a person sees. They meet only through `packages/shared` and the event stream. Pick roles by strength: A needs Node and API debugging, B needs React and animation.

### Member A: engine and agents

| Window | Task | Done when |
| --- | --- | --- |
| 0:00–0:30 | pnpm monorepo (`apps/server`, `apps/web`, `packages/shared`). Shared types. A mock script that replays a scripted Kevin turn every 5 seconds. TinyFish smoke test | B sees mock events; one `streaming_url` opens in a browser |
| 0:30–1:15 | `reduce()` and the JSONL event log. Persona cards. Brain calls for goal and decision, checked with zod | A fake goal and fake result produce the right state in a test |
| 1:15–2:00 | TinyFish runner: run-sse, output schema, verify, cancel on timeout. Wire one full turn | Gate 2 passes on B's screen |
| 2:00–3:15 | Director loop for three characters, slot scheduler, lite then stealth retry, restore from log, day clock, pre-flight script | Gate 3 passes |
| 3:15–4:30 | The seven world events as engine rules, reaction calls, persona swap with inventory review, characters reacting to each other | Gate 4 passes |
| 4:30–5:15 | Life report events (summary, biggest regret), replay mode, PIN check on `/api/cmd` | A saved log replays with its original timing |
| 5:15–6:00 | Pre-flight, start the live run, save the rehearsal log as the backup, operate the controls during rehearsal | Two clean rehearsals |

### Member B: stage and show

| Window | Task | Done when |
| --- | --- | --- |
| 0:00–0:30 | Vite, React and Tailwind. Retro desktop shell. A `useGame()` hook that reads the event stream and runs the shared `reduce()` | Mock events change the screen |
| 0:30–1:15 | Three panels: DiceBear pixel portrait, money, joy and stress bars, phase badge, dialogue bubble | Panels animate on mock events |
| 1:15–2:00 | Live browser slot (iframe, step caption, queued state), world activity log | Gate 2 passes |
| 2:00–3:15 | Expanded view (inventory as receipt cards, decision history, diary). `/control` page with PIN. Howler sounds for purchase, pass and event | Gate 3 passes |
| 3:15–4:30 | God Mode buttons and event banners, three reaction bubbles at once, portrait moods, swap animation | Gate 4 passes |
| 4:30–5:15 | Life report screen, `/vote` page with QR code and live bars, REPLAY badge, announcer voice if time allows | A full run ends on the report and vote |
| 5:15–6:00 | Record a screen capture of the best rehearsal, run the slides or talk, present | Two clean rehearsals |

### Working rules

- Commit `packages/shared` first. Change it only when both agree, and say so out loud.
- B is never blocked: `pnpm mock` keeps working all day, even after the real server is up.
- At each gate, stop for five minutes, look at the real screen together, and update the cut list.
- API keys live only in the server's `.env`, which is in `.gitignore`. The browser never sees a key.
- After Gate 4, no new features. Only fixes, polish and rehearsal.

## Risks and fallbacks

Most live-demo failures here come from the network, not the code, so every fallback keeps the show moving without a live browser.

| Risk | What you will see | Fallback |
| --- | --- | --- |
| Concurrency stays at 2 | One character is always queued | The scheduler plus "thinking" lines; all three lives stay on screen |
| A site blocks or slows down | Red in pre-flight, failed runs | Stealth retry, then drop the site. Each persona has three or four sites |
| Live iframe goes blank | Empty browser panel | Show step captions and the last product image; check the sandbox allows scripts |
| Bad model output | zod parse error | Retry once with the error, then a canned line and a pass |
| Slow venue Wi-Fi | Runs time out | Phone hotspot; replay mode with a visible REPLAY badge |
| Run too slow for the slot | No purchases when you start talking | Start the live run 8 minutes before your slot |
| Wrong currency | Prices in INR or EUR | Allowlist USD sites; skip results that are not USD |
| Credits run out | Wallet or 402 errors | Check the balance at Gate 3; ask organizers early; cap steps |
| Embarrassing product | A blocked item name | Item blocklist and read-only goal text; the character passes |

## Demo plan and judging angle

Keep the original two-minute script. Make three changes so the demo proves real web work, not just jokes.

1. **Start live early.** Start the run 8 minutes before your slot so every character already owns something when you begin.
2. **Hand a judge the phone.** At 0:55, give a judge the `/control` page and ask, "Would you like to ruin their lives?" A physical handover is memorable.
3. **Click a receipt.** At 0:25, open one receipt card's source link in a new tab. The judges see the same product and price on the real site.

TinyFish hackathons judge apps that do real work on the live web. Put a small "web evidence" counter in the stage's corner: pages opened, prices verified, sites visited. In the pitch, spend one sentence on reliability: structured output, verified prices, stealth retry, read-only runs.

**After the hackathon.** The same engine is a synthetic shopper testbed. Point personas at a store and see where each one gets stuck, what it buys and what it ignores. That is a stronger story for the TinyFish accelerator than a game alone.

**Open questions.** How long is the build window and how many minutes is the demo slot? Do hackathon keys get a higher concurrency limit or extra credits? Is any prep allowed before kickoff (prompts, site lists, art), or only planning?

## Sources

- [TinyFish docs: live browser preview](https://docs.tinyfish.ai/live-preview)
- [TinyFish docs: endpoints and SSE events](https://docs.tinyfish.ai/key-concepts/endpoints)
- [TinyFish docs: structured output](https://docs.tinyfish.ai/tinyagent/how-to/structured-output.md)
- [TinyFish docs: common patterns (validation, retries)](https://docs.tinyfish.ai/common-patterns.md)
- [TinyFish pricing (concurrency limits)](https://tinyfish.ai/pricing)
- [Cookbook issue on iframe sandbox for the live stream](https://backiee.wasmer.app/https_github_com/tinyfish-io/tinyfish-cookbook/issues/86)
- [LiteLLM TinyFish page (per-step rate)](https://docs.litellm.ai/docs/pass_through/tinyfish)
