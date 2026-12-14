# NPC.exe: Member A build spec (engine and agents)

> **For the coding agent (Claude Code / OpenCode / any AI).** Read this whole file and every file in `packages/shared/src/` before writing code. Build `apps/server` only. Work through the milestones in order, and finish each one's checks before moving on. When a decision is not covered here, pick the simplest option that keeps the live demo safe and note it in `apps/server/NOTES.md`.

---

## 0. Hard rules

1. **Only create or edit files inside `apps/server/`.** Never edit `packages/shared/`, `apps/web/`, the root `package.json`, `pnpm-workspace.yaml` or `tsconfig.base.json`. A teammate builds `apps/web` in parallel, and the branches are merged later.
2. **Import all types, constants and the reducer from `@npc/shared`.** Never redefine `GameEvent`, `GameState`, `Command`, `PERSONAS`, `WORLD_EVENTS`, `reduce`, `API`, `SSE`, `API_PORT` and so on. If the contract seems wrong, stop and write the issue in `apps/server/NOTES.md` under "Contract questions". Do not work around it.
3. **The server is the only writer of game state.** Every change is an event appended through one function (`emit()`), and state is always `reduce(state, event)`. Never mutate state by hand.
4. **The engine owns the numbers, not the language model.** The model proposes goals, decisions and stat changes. The engine checks budgets, deducts money exactly once per `runId`, and clamps model-proposed stat changes to −30..+30 per event.
5. **Secrets stay on the server.** API keys only in `apps/server/.env` (git-ignored). Never log full keys. Never send keys or raw model prompts to the browser.
6. **TinyFish runs are read-only.** No add to cart, no checkout, no sign-in, no typing except into a site search box. This is enforced in the goal text *and* by checking the result's host against an allowlist.
7. TypeScript strict. `pnpm --filter server typecheck` must pass at the end of every milestone.

---

## 1. What we are building

NPC.exe is a live hackathon demo for the TinyFish hackathon. Three AI characters (Chad the Hustler, Zen the Philosopher, Kevin the Idiot) each get $1,000 of game money and one in-game month to improve their lives. On their turns they browse **real shopping websites** through TinyFish's browser agent, and the audience watches the live browser inside each character's panel. A judge can trigger world events from their phone. At the end each character gets a life report, and the audience votes.

**Member A (you)** builds `apps/server`: the game engine, language-model calls, TinyFish runs, and the HTTP/SSE API.
**Member B** builds `apps/web`: every screen. It only reads your events and sends commands.

```
                 ┌──────────────── apps/server (YOU) ────────────────┐
 /control ─cmd──▶│ API + SSE hub ─▶ EventStore (emit → reduce → log) │──SSE──▶ stage, control, vote
 /vote ───vote──▶│        ▲                   ▲                      │
                 │    Director ── turns ──▶ Brain (LLM)              │
                 │        └────────────────▶ TinyFish runner ────────┼──▶ TinyFish Agent ──▶ real sites
                 └────────────────────────────────────────────────────┘
```

Member B has a **mock server** that speaks the same protocol on the same port (8787). When your server is ready it takes over that port, and the web app needs no change. Match the protocol exactly.

---

## 2. Repo layout

```
apps/server/
├─ package.json            name MUST be "server"
├─ tsconfig.json           extends ../../tsconfig.base.json
├─ .env.example            committed; .env is git-ignored
├─ NOTES.md                decisions, contract questions, verified TinyFish field names
├─ runs/                   JSONL event logs (git-ignored)
├─ scripts/
│  ├─ tf-smoke.ts          one TinyFish run, prints events (Milestone 1)
│  └─ preflight.ts         tests every allowlisted site (Milestone 3)
└─ src/
   ├─ index.ts             express app, routes, boot
   ├─ config.ts            env parsing with zod
   ├─ store.ts             EventStore: emit, state, history, JSONL, broadcast
   ├─ sse.ts               /api/stream handler
   ├─ routes.ts            /api/cmd, /api/vote, /api/health
   ├─ director.ts          sim lifecycle, day clock, per-character loops, pause gate
   ├─ turn.ts              one character turn, start to finish
   ├─ world.ts             world event rules (God Mode)
   ├─ report.ts            life reports at the end
   ├─ replay.ts            replay a saved JSONL with original timing
   ├─ brain/
   │  ├─ llm.ts            provider adapter: generateJSON<T>(schema, system, user, opts)
   │  ├─ personas.ts       persona cards (personality, voice, shopping style)
   │  ├─ prompts.ts        prompt builders
   │  ├─ schemas.ts        zod schemas for every model output
   │  └─ fallbacks.ts      canned lines per persona when the model fails
   └─ tinyfish/
      ├─ client.ts         run-sse call, SSE parsing, cancel
      ├─ runner.ts         browse(): slots, retries, verify, emits run events
      ├─ slots.ts          fair semaphore sized by TF_CONCURRENCY
      ├─ sites.ts          per-persona site allowlist + search URL builders
      ├─ verify.ts         price parsing, host check, block-word scan, item blocklist
      └─ fake.ts           FAKE_BROWSER mode: scripted results, no credits spent
```

`apps/server/package.json`:

```json
{
  "name": "server",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "start": "tsx src/index.ts",
    "typecheck": "tsc --noEmit -p .",
    "smoke": "tsx scripts/tf-smoke.ts",
    "preflight": "tsx scripts/preflight.ts",
    "test": "tsx --test src/**/*.test.ts"
  },
  "dependencies": { "@npc/shared": "workspace:*" }
}
```

Dependencies: `express`, `zod`, `dotenv`, `@google/genai` (Gemini) and/or `openai`. Dev: `tsx`, `typescript`, `@types/express`, `@types/node`. Use Node 20+ built-in `fetch`; no axios.

---

## 3. Configuration (`.env.example`)

```bash
# TinyFish
TINYFISH_API_KEY=
TF_CONCURRENCY=2          # parallel browser runs; raise only if your account allows it
TF_MAX_STEPS=20
TF_TIMEOUT_MS=90000       # cancel a run after this long
FAKE_BROWSER=0            # 1 = no TinyFish calls, scripted results (develop without spending credits)

# Language model
LLM_PROVIDER=gemini       # gemini | openai
GEMINI_API_KEY=
GEMINI_MODEL=             # a fast "flash"-class model name from the provider's docs
OPENAI_API_KEY=
OPENAI_MODEL=
LLM_TIMEOUT_MS=8000

# Game
CONTROL_PIN=1234
SIM_MINUTES=9             # real minutes for the full 30-day month
TURN_COOLDOWN_MS=4000
SWAP_MODE=pair            # pair = Kevin <-> Zen (the rehearsed moment); rotate = all three rotate
PUBLIC_DEMO=1             # 1 = stricter item blocklist
```

Parse with zod in `config.ts`. Fail fast with a readable message if a required key is missing, unless `FAKE_BROWSER=1` (then TinyFish is optional).

---

## 4. The protocol you must serve (exactly)

Read `packages/shared/src/constants.ts`. Summary:

### 4.1 `GET /api/stream` (server-sent events)

```ts
res.writeHead(200, {
  'Content-Type': 'text/event-stream',
  'Cache-Control': 'no-cache, no-transform',
  Connection: 'keep-alive',
  'X-Accel-Buffering': 'no',
});
res.flushHeaders();
// 1. reset
res.write(`event: ${SSE.reset}\ndata: {}\n\n`);
// 2. full history of the CURRENT simulation (from the latest SIM_STARTED, inclusive), in order
for (const e of store.history()) res.write(`event: ${SSE.game}\nid: ${e.seq}\ndata: ${JSON.stringify(e)}\n\n`);
// 3. then live events, plus a ": ping\n\n" comment every 15 s
```

- Do not use Last-Event-ID. Every connection gets reset + full history.
- No compression middleware on this route. Remove the client on `close`.
- Before the first `START`, history is empty (the client shows "waiting").

### 4.2 Commands and votes

| Route | Body | Rules |
| --- | --- | --- |
| `POST /api/cmd` | `Command` | Header `x-pin` must equal `CONTROL_PIN`, else 401 `{ ok:false, error:'bad pin' }`. Validate the body with zod. Return `{ ok:true }` as soon as the command is accepted; results arrive as events. |
| `POST /api/vote` | `VoteRequest` | One vote per voter per sim. Identify the voter by an `npc_voter` cookie (random id, set if missing). Emits `VOTE`. Duplicate returns `{ ok:false, error:'already voted' }`. |
| `GET /api/health` | | `{ ok:true, status, mode, backend:'server' }` |

Command behaviour:

| Command | Allowed when | Effect |
| --- | --- | --- |
| `START` | `idle` or `ended` | New `simId`, emit `SIM_STARTED { mode:'live', totalDays: TOTAL_DAYS, startCents: START_CENTS }`, start the clock and the three character loops |
| `PAUSE` | `running` | Emit `SIM_PAUSED`; the clock stops; loops wait at their next gate. In-flight browser runs may finish, but no decision is applied until resume |
| `RESUME` | `paused` | Emit `SIM_RESUMED` |
| `END` | `running` / `paused` | Cancel in-flight runs, emit `SIM_ENDED { reason:'manual' }`, then life reports |
| `INJECT` | `running` | World event rules (section 8) |
| `REPLAY` | `idle` / `ended` | Section 10 |

Allow CORS for any origin (the web app may connect directly in some setups).

---

## 5. EventStore (`store.ts`): the heart of the server

```ts
class EventStore {
  emit(input: EventInput): GameEvent;    // stamps seq (++), at = Date.now(); state = reduce(state, e);
                                         // appends to the JSONL file; broadcasts to SSE clients; returns e
  get state(): GameState;
  history(): GameEvent[];                // events from the latest SIM_STARTED onward
  restore(file: string): void;           // rebuild from JSONL; seq continues from the max seq in the file
}
```

- `seq` is strictly increasing for the life of the process, across simulations.
- JSONL file: `runs/<ISO timestamp>-<simId>.jsonl`, one `GameEvent` per line, appended synchronously (`fs.appendFileSync` is fine at this volume).
- `RESTORE=1` on boot loads the newest file, rebuilds state, and emits `SIM_PAUSED` if that sim was running, so the host can `RESUME` after a crash.
- Everything else in the server reads state through `store.state`. Nothing keeps its own copy of money or inventory.

---

## 6. Director and turns

### 6.1 Clock

- Day length = `SIM_MINUTES * 60000 / TOTAL_DAYS` (9 minutes gives 18 s per day). Emit `DAY_TICK { day }` each day. After day 30, end with `SIM_ENDED { reason:'time' }`.
- Turns are **not** tied one-to-one to days. Each character runs its own loop: turn, cooldown, next turn, until the sim ends or it goes offline. A turn with browsing takes roughly 30–90 s, so each character gets about 6–10 turns per month.
- Stagger the three loops' first turns by 1.5 s.
- **Pause gate:** `await director.gate()` before every step that emits an event or starts a model or browser call. It resolves immediately when running, waits while paused, and throws `SimEnded` when ended.

### 6.2 One turn (`turn.ts`): exact event order

Member B's screens are built around this order. Keep it.

```
GOAL_SET            brain.goal()  (persona, state summary, memories, recent world events, pending directive)
RUN_QUEUED          runner asks for a browser slot
  THINKING          only if still queued after 6 s; again every 10 s (max 3), from brain.thinking()
RUN_STARTED         { runId, url, site }   url = the site's search URL for goal.searchQuery
STREAM_URL          { runId, url }         as soon as TinyFish sends it
RUN_STEP ×n         { runId, text }        from TinyFish PROGRESS "purpose"; throttle to at most 1 per 1.5 s
RUN_RESULT          { runId, item }        verified item  ─┐
   or RUN_FAILED    { runId, reason, blocked }             ─┴─ on failure: SAY (fallback line) → PHASE IDLE → next turn
DECISION            brain.decide()  { decision, dialogue, runId }
PURCHASE            only if decision = BUY AND engine allows it (6.3)   ─┐
   or PASS          { reason }                                          ─┘
STATS_CHANGED       clamped deltas from the decision (omit if all zero)
DIARY               one line
PHASE IDLE          after TURN_COOLDOWN_MS
```

### 6.3 Engine checks before `PURCHASE`

- `priceCents <= state.characters[id].cents` (purchases never create debt; world events may).
- `priceCents <= goal.maxBudgetCents * 1.25` (small tolerance, so the joke purchases still happen).
- This `runId` has not already been purchased (keep a `Set<string>`).
- Item passes the blocklist (section 7.5).
- If any check fails, emit `PASS` with a reason in the character's voice (e.g. "Can't afford it. Yet.").

The `Item` for `PURCHASE`: `{ ...found, runId, day: state.day, reason: decision.reason, boughtAt: Date.now() }`.

### 6.4 Memories and self-story

Build memories from state, not a separate store: the last 6 entries of `character.history`, plus inventory names, plus the last 2 world events. Keep a server-only `selfStory` per character (one sentence), updated by the model every 3 turns. That keeps prompts small and fast.

---

## 7. TinyFish integration (`src/tinyfish/`)

### 7.1 Verify the API first (Milestone 1)

Check these against the official docs before coding the client, and write what you found in `NOTES.md`:
https://docs.tinyfish.ai/key-concepts/endpoints, https://docs.tinyfish.ai/agent/reference, https://docs.tinyfish.ai/tinyagent/how-to/structured-output, https://docs.tinyfish.ai/common-patterns

What the docs describe (confirm exact field names):

- `POST https://agent.tinyfish.ai/v1/automation/run-sse`, header `X-API-Key`, JSON body with required `url` and `goal`, plus optional `output_schema`, `agent_config.max_steps`, and a browser profile (lite by default, stealth for sites that block bots) with optional `proxy_config`.
- SSE events, each a `data: {json}` line with `type`: `STARTED` (`run_id`), `STREAMING_URL` (`streaming_url`), `PROGRESS` (`purpose`), `HEARTBEAT`, `COMPLETE` (`status`, `result`, maybe `error`). **Log one raw `COMPLETE` payload in the smoke test** and adapt the parser; `result` may arrive as an object or a JSON string.
- Cancel: `POST https://agent.tinyfish.ai/v1/runs/{run_id}/cancel` with the same header.
- Default concurrency is 2 runs per account. Extra requests may queue on TinyFish's side; our own `slots.ts` must keep us at `TF_CONCURRENCY` anyway, so the queue shows on screen.

You may use the official `@tiny-fish/sdk` (`client.agent.stream(...)` with `onStarted`, `onStreamingUrl` and similar callbacks) if it works in the smoke test. Otherwise use raw `fetch` and parse SSE by hand (split on blank lines, read `data:` lines). Either way, `client.ts` exposes:

```ts
runSse(opts: {
  url: string; goal: string; outputSchema: object; profile: 'lite' | 'stealth';
  maxSteps: number; timeoutMs: number; signal?: AbortSignal;
  onStarted(runId: string): void; onStreamingUrl(url: string): void; onProgress(text: string): void;
}): Promise<{ runId: string; status: string; result: unknown; error?: string }>
```

On timeout: call cancel, abort the fetch, and return `status: 'TIMEOUT'`.

### 7.2 Output schema (all strings; parse on our side)

```ts
export const PRODUCT_SCHEMA = {
  type: 'object',
  properties: {
    product_name: { type: 'string' },
    price: { type: 'string' },        // "$199.99", "Free" — never a number: values with a currency symbol get dropped
    currency: { type: 'string' },
    product_url: { type: 'string' },
    image_url: { type: 'string' },
    rating: { type: 'string' },
  },
  required: ['product_name', 'price', 'product_url'],
};
```

### 7.3 Goal text (`goalText(goal)`)

```
You are browsing a shopping site to look at ONE product for: "<goal.action>".
Pick the single best match from the search results, open its product page, and read it.
Maximum price the shopper wants: $<budget>. Prefer items at or under that price.
READ ONLY: do not add to cart, do not buy, do not sign in, do not accept cookies beyond closing the banner,
do not type anywhere except the site's own search box.
Stop on the product page. Return JSON with product_name, price (as shown, with currency symbol),
currency, product_url (the product page URL), image_url, rating.
If the site shows a captcha, an access-denied page or a login wall, return product_name "BLOCKED".
```

### 7.4 Sites (`sites.ts`)

```ts
export interface Site { host: string; label: string; category: string; searchUrl(q: string): string; }
export const SITES: Record<CharId, Site[]> = { chad: [...], zen: [...], kevin: [...] };
```

- Three or four sites per **persona** (when Kevin has Zen's personality, he uses Zen's sites).
- Chad: courses, business gear, gym and productivity gadgets. Zen: retreats and experiences, books, hobby and craft supplies, plants. Kevin: novelty and gag gifts, costumes, gadgets.
- Criteria: prices in USD, no login wall for search or product pages, loads fast, does not block bots in the preflight test. Large marketplaces often have strong bot protection; test them, don't assume.
- Leave the real hostnames as `TODO` placeholders with comments. **The team picks and tests them** with `pnpm --filter server preflight`. The model may only choose a `site` from the persona's list; reject anything else and fall back to the first site.

### 7.5 Verify (`verify.ts`)

- `parsePrice("$1,299.99") → 129999`, `"Free"` / `"$0"` → 0, anything without a recognisable USD amount → invalid. Non-USD currency → invalid.
- Host check: `new URL(product_url).hostname` must equal or end with `.${site.host}`.
- Block words anywhere in the result (case-insensitive): `captcha`, `blocked`, `access denied`, `unable to`, `could not`, `verify you are human`, `BLOCKED`. Set `blocked: true` for these.
- Item blocklist on the product name (when `PUBLIC_DEMO=1`): weapons and ammunition, adult or sexual products, drugs and paraphernalia, tobacco and vapes, prescription medicine, and anything else you would not show to a room of judges. Blocked items become a `PASS` ("Even I have standards."), never a purchase.
- Unit-test `parsePrice` and the host check (`node:test`).

### 7.6 Runner (`runner.ts`)

```ts
async function browse(char: CharId, goal: Goal): Promise<{ ok: true; item: FoundItem } | { ok: false; reason: string; blocked: boolean }>
```

1. `emit RUN_QUEUED`; `await slots.acquire(char)` (fair: the character who browsed least recently goes first). While waiting, the turn emits `THINKING` lines (6.2).
2. Try profile `lite`. If the result is blocked, try `stealth` (with a US proxy if supported) once. Do not retry non-block failures.
3. Emit `RUN_STARTED` from the `onStarted` callback (use TinyFish's `run_id` as our `runId`), `STREAM_URL` and `RUN_STEP` from the callbacks.
4. Always release the slot in `finally`.
5. On `END`, cancel every in-flight run.

### 7.7 Fake browser (`fake.ts`, `FAKE_BROWSER=1`)

Returns plausible scripted items per persona after 6–12 s, emits 3–4 fake steps, and uses `streamingUrl = "about:blank"`. Lets you develop the brain and director without spending credits. Never on during the real demo; the health endpoint should log a warning at boot when it is on.

### 7.8 Cost guard

Agent runs are billed per step (about $0.016 a step at published rates). Keep `TF_MAX_STEPS` around 20. Log each run's step count if the `COMPLETE` payload provides it, and a running total at `SIM_ENDED`.

---

## 8. World events (`world.ts`)

`INJECT` emits `WORLD_EVENT { id, title, description }` from `WORLD_EVENTS[id]`, then applies the rule, then asks the brain for one `REACTION` per character **in parallel** (6 s timeout each, fallback canned line), emitting each as soon as it arrives. In-flight browser runs are not cancelled; the next `decide()` sees the new world.

| Event | Rule |
| --- | --- |
| `rent_due` | `STATS_CHANGED { cents: -50000, stress: +20, reason: 'rent' }` for each character (debt allowed) |
| `breakup` | `STATS_CHANGED { joy: -30, stress: +15, reason: 'breakup' }` |
| `inheritance` | `STATS_CHANGED { cents: +500000, joy: +10, reason: 'inheritance' }` |
| `friend_birthday` | Set a directive for each character's next turn: goal must be a gift for their best friend within the remaining budget |
| `free_vacation` | Directive for the next turn: choose a destination (browse an experiences/travel site from the persona's list if there is one; otherwise a model-only `SAY` naming the destination, plus joy +15) |
| `internet_shutdown` | No new turns start. Each character gets one last model-only decision: `SAY` with their final words, then `WENT_OFFLINE { lastWords }`. A run already in flight may finish and be decided first |
| `personality_swap` | `PERSONA_SWAPPED`: `SWAP_MODE=pair` swaps Kevin and Zen; `rotate` gives chad→zen, zen→kevin, kevin→chad. Then, for each changed character, immediately an **inventory review**: the model, now in the new persona, looks at its own inventory and says one line (`SAY`), e.g. "Why do I own three fog machines?". No browsing. This is the rehearsed demo moment, so make it fast and reliable |

**Characters react to each other (nice to have):** after a `PURCHASE`, with 30% chance one other random character gets a model-only `SAY` reacting to it (8 s timeout, skip on failure). Max one such line every 20 s.

---

## 9. Brain (`src/brain/`)

### 9.1 Adapter

```ts
generateJSON<T>(schema: z.ZodType<T>, system: string, user: string, opts?: { timeoutMs?: number; temperature?: number }): Promise<T>
```

- Use the provider's JSON output mode. Validate with zod. On a parse or validation failure, retry once with the error appended to the prompt. On a second failure or a timeout, throw `BrainError`; callers use `fallbacks.ts`.
- Temperature around 0.9 for personality lines, 0.4 for goals and decisions.
- Never show raw model errors on screen.

### 9.2 Personas (`personas.ts`)

For each of `chad`, `zen`, `kevin`: personality, values, shopping style, voice rules, and 2 example lines. Build on `PERSONAS` from shared (name, title, quote).

- **Chad**: wants to be a millionaire; everything is an "investment"; buys courses and gear before having a business; speaks in hustle-culture slogans.
- **Zen**: values peace over money; looks for free or cheap experiences, hobbies, retreats; often decides he already has enough; calm, gently absurd philosophy.
- **Kevin**: trusts life hacks and star ratings; distracted by unusual products; buys ridiculous things for oddly specific reasons; earnest, cheerful, never ashamed.
- Voice rule for all: lines under 100 characters, no hashtags, no emoji, PG-13, never mean about real groups of people.

### 9.3 Calls and schemas (`schemas.ts`)

| Call | Output (zod) | Notes |
| --- | --- | --- |
| `goal()` | `{ thought ≤120, action ≤60, searchQuery ≤40, maxBudgetDollars 0–5000, site }` | `site` must be one of the persona's hosts. Convert dollars to cents in the engine |
| `thinking()` | `{ text ≤90 }` | While queued |
| `decide()` | `{ decision: 'BUY'\|'PASS', dialogue ≤100, reason ≤80, joyChange, stressChange, confidenceChange (each −30..30), diary ≤160 }` | Sees the verified item, current balance and the latest world events |
| `react()` | `{ text ≤90 }` | One per world event |
| `inventoryReview()` | `{ text ≤100 }` | After a swap, in the *new* persona |
| `say()` | `{ text ≤90 }` | Reacting to another character, last words, failures |
| `selfStory()` | `{ text ≤140 }` | Every 3 turns |
| `lifeReport()` | `{ title ≤40, summary ≤220, biggestRegret ≤100 }` | At the end, from the full history |

The state summary in every prompt: day, money (`formatCents`), joy, stress, confidence, inventory names, last 6 history lines, self-story, active directive, the last 2 world events.

### 9.4 Fallbacks (`fallbacks.ts`)

At least 3 canned lines per persona for: thinking, pass, failure, reaction (generic), last words, inventory review, and a fallback life report. The show must go on when the model is slow.

---

## 10. End, life reports, replay

- **End:** on `SIM_ENDED` (time or manual), cancel in-flight runs and stop loops. Then for chad, zen, kevin in order: `lifeReport()` and emit `LIFE_REPORT` (1.5 s apart; fallback on failure). Log the TinyFish step total.
- **Replay (`REPLAY` command):** load `runs/<file>` (default: the newest file that contains a `SIM_ENDED`). Re-emit its events from `SIM_STARTED` onward through the store with the **original relative timing** (the delay between consecutive `at` values, capped at 5 s). Set `SIM_STARTED.data.mode = 'replay'`. Skip `VOTE` events, so votes are live. Do not write a new JSONL file during a replay. Member B shows a REPLAY badge whenever `mode === 'replay'`.

---

## 11. Scripts

- `scripts/tf-smoke.ts`: one TinyFish run on a simple public product page. Prints every SSE event (raw), the streaming URL, the `COMPLETE` payload and the elapsed time. Milestone 1.
- `scripts/preflight.ts`: for every site in `SITES`, run one search with a harmless query and the real goal text. Print a table: site, status (GREEN / RED), seconds, product, parsed price, reason. Writes `runs/preflight.json`. It costs credits, so it asks "Run N sites? (y/n)" first. Run it before rehearsal and about 30 minutes before the demo.

---

## 12. Milestones and checks (aligned with the team's gates)

**M1, by 0:30**
- [ ] `pnpm dev:server` boots on 8787; `/api/health` answers `backend:'server'`.
- [ ] `/api/stream` sends `reset` and pings. `curl -N localhost:8787/api/stream` shows them.
- [ ] `pnpm --filter server smoke` prints a real `STREAMING_URL` that opens in a browser. TinyFish field names are recorded in `NOTES.md`.

**M2, by 2:00: one real Kevin turn**
- [ ] `store.ts` with JSONL; `START` from curl with the PIN emits `SIM_STARTED`.
- [ ] Brain `goal()` and `decide()` work with zod and fallbacks.
- [ ] One full Kevin turn with real TinyFish emits the exact order in 6.2, and Member B's screen shows it (see 14.2 for testing across both branches).

**M3, by 3:15: three lives**
- [ ] Director runs three loops with the day clock; pause and resume work; `END` stops cleanly.
- [ ] `slots.ts` keeps at most `TF_CONCURRENCY` runs; the third character emits `RUN_QUEUED` and `THINKING`.
- [ ] Lite → stealth retry on blocks; timeout cancels the run; engine checks in 6.3 hold (test with a cheap budget).
- [ ] `RESTORE=1` recovers after killing the server mid-run.
- [ ] Preflight script works; at least 2 GREEN sites per persona.
- [ ] Runs 5 minutes with three characters and no crash.

**M4, by 4:30: God Mode (feature freeze after this)**
- [ ] All 7 world events behave as in section 8, with reactions arriving within a few seconds.
- [ ] Personality swap plus inventory review lands in under 8 s after the button press.
- [ ] Internet shutdown ends turns with last words and `WENT_OFFLINE` for everyone.

**M5, by 5:15: endgame**
- [ ] `END` produces three `LIFE_REPORT`s; time-based end works.
- [ ] Votes: one per cookie per sim.
- [ ] `REPLAY` plays a saved run with timing and `mode:'replay'`.
- [ ] `pnpm --filter server typecheck` and `test` pass.

---

## 13. Quality bar

- The server never crashes on a bad model output, a TinyFish error or a dropped SSE client. Wrap every turn in try/catch: on an unexpected error, log it, emit a fallback `SAY` and `PHASE IDLE`, and continue the loop.
- Each emitted text field is trimmed to the lengths above before emitting.
- Logs: one concise line per event in the console (`[d12] kevin PURCHASE Inflatable T-Rex $199.99`), errors in red. Never log API keys.
- No database, no login system, no queues beyond `slots.ts`. In-memory plus JSONL is enough.

---

## 14. Merging with Member B

### 14.1 Branches

Both start from the same initial commit (`packages/shared` and root files). You work on `member-a`, your teammate on `member-b`. Only `apps/server/**` changes on your branch.

### 14.2 Testing together before the final merge (Gate 2 onward)

```bash
git fetch origin
git checkout -b integration member-a
git merge origin/member-b       # the only conflict should be pnpm-lock.yaml
pnpm install
pnpm dev                        # server on 8787 + web on 5173
```

Throw the `integration` branch away afterwards and keep working on `member-a`.

### 14.3 Final merge

Merge both into `main`. Resolve `pnpm-lock.yaml` by taking either side, then `pnpm install` and commit. Then run the smoke test:

- [ ] `/api/health` reports `backend:'server'` (stop Member B's mock first; it uses the same port).
- [ ] START from `/control` on a phone → panels fill → a real TinyFish stream renders in the iframe.
- [ ] One real purchase matches the real product page (name, price, link).
- [ ] `rent_due` and `personality_swap` from the phone.
- [ ] END → three life reports → votes from two phones.
- [ ] REPLAY of the rehearsal run shows the REPLAY badge.
