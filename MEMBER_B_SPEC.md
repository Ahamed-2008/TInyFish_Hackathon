# NPC.exe: Member B build spec (stage and show)

> **For the coding agent (Claude Code / OpenCode).** Read this whole file before writing code. Build `apps/web` only. Work through the milestones in order, and finish each one's acceptance checks before moving on. When a decision is not covered here, pick the simplest option that keeps the demo working and note it in `apps/web/NOTES.md`.

---

## 0. Hard rules

1. **Only create or edit files inside `apps/web/`.** Never edit `packages/shared/`, `apps/server/`, the root `package.json`, `pnpm-workspace.yaml` or `tsconfig.base.json`. A teammate builds `apps/server` in parallel, and the two branches are merged later. Touching anything else causes merge conflicts.
2. **Import all types, constants and the reducer from `@npc/shared`.** Never copy or redefine `GameEvent`, `GameState`, `CharId`, `PERSONAS`, `WORLD_EVENTS`, `reduce`, `formatCents` and so on. If the contract seems wrong, stop and write the issue in `apps/web/NOTES.md` under "Contract questions". Do not work around it.
3. **The screen never computes game rules.** Money, stats, inventory and phase come only from `reduce()` applied to server events. The web app may compute *display-only* values (achievements, financial-sense %, vote percentages).
4. **No API keys in the web app.** It talks only to `/api/*` on its own origin (Vite proxies to port 8787). It never calls TinyFish or a language model directly.
5. **Projector first.** Design for 1920×1080 seen from the back of a room, then check 1366×768. Body text is never below 18px on the stage screen.
6. TypeScript strict. `pnpm --filter web typecheck` and `pnpm --filter web build` must pass at the end of every milestone.

---

## 1. What we are building

NPC.exe is a live hackathon demo for the TinyFish hackathon. Three AI characters (Chad the Hustler, Zen the Philosopher, Kevin the Idiot) each get $1,000 of game money and one in-game month (30 days, one turn per day) to improve their lives. On their turns they browse **real shopping websites** through TinyFish's browser agent, and the audience watches the live browser inside each character's panel. A judge can trigger world events ("Rent is due", "Personality swap") from their phone. At the end each character gets a life report, and the audience votes on who lived the best life.

**Member A** builds `apps/server`: game engine, language-model calls, TinyFish runs. It writes events.
**Member B (you)** builds `apps/web`: every screen people see. It reads events and sends commands.

```
apps/server (Member A)  ── SSE events ──▶  apps/web (YOU)
        ▲                                     │
        └──────── POST /api/cmd, /api/vote ───┘
            both import packages/shared (frozen contract)
```

Until the real server exists, you build and run a **mock server** (section 9) on the same port, speaking the exact same protocol.

---

## 2. Repo layout

```
npc-exe/
├─ package.json            root scripts (do not edit)
├─ pnpm-workspace.yaml
├─ tsconfig.base.json
├─ packages/shared/        FROZEN contract: types.ts, constants.ts, reduce.ts
├─ apps/server/            Member A (does not exist on your branch, ignore)
└─ apps/web/               YOU
   ├─ package.json         name MUST be "web"
   ├─ index.html
   ├─ vite.config.ts
   ├─ tsconfig.json        extends ../../tsconfig.base.json
   ├─ mock/                mock server (section 9)
   ├─ public/sfx/          sound files (optional, see 8.2)
   └─ src/
      ├─ main.tsx, App.tsx (router)
      ├─ game/             useGame hook, api client, selectors, achievements
      ├─ screens/          Stage, Control, Vote
      ├─ components/       Window, CharacterPanel, BrowserView, Bubble, StatBar, ActivityLog,
      │                    EventBanner, ReceiptCard, CharacterModal, LifeReport, VoteBars, ...
      ├─ fx/               sound, announcer
      └─ styles.css
```

`apps/web/package.json` must include these scripts:

```json
{
  "name": "web",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite --host",
    "build": "tsc --noEmit -p . && vite build",
    "preview": "vite preview --host",
    "typecheck": "tsc --noEmit -p .",
    "mock": "tsx mock/server.ts"
  },
  "dependencies": { "@npc/shared": "workspace:*" }
}
```

`--host` matters: judges' and audience phones on the venue Wi-Fi must reach the dev server by LAN IP.

---

## 3. Tech stack (use exactly these)

| Need | Package |
| --- | --- |
| Build | `vite`, `@vitejs/plugin-react`, `typescript` |
| UI | `react`, `react-dom`, `react-router-dom` |
| Styling | Tailwind CSS v4 (`tailwindcss`, `@tailwindcss/vite`) |
| Animation | `motion` (the package formerly called Framer Motion; import from `motion/react`) |
| Portraits | `@dicebear/core`, `@dicebear/collection` (style `pixelArt`), rendered in the browser to an SVG data URI |
| Sound | `howler` (+ `@types/howler`) |
| QR code | `qrcode.react` |
| Fonts | `@fontsource/press-start-2p` (headings, numbers), `@fontsource/vt323` (body). Bundled locally; do not load from Google at runtime because venue Wi-Fi is unreliable |
| Mock server | `express`, `tsx`, `@types/express` (dev dependencies) |

`vite.config.ts`:

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';
import { API_PORT } from '@npc/shared';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    proxy: { '/api': { target: `http://localhost:${API_PORT}`, changeOrigin: true } },
  },
});
```

> If importing `@npc/shared` inside `vite.config.ts` causes trouble, hard-code `8787` there with a comment pointing to `API_PORT`.

SSE through the Vite proxy: if events arrive in bursts instead of live, set `proxy['/api'].configure` to disable buffering, or have the client connect directly to `http://<host>:8787/api/stream` using `VITE_API_ORIGIN`. Test this in Milestone 1.

---

## 4. The contract (read `packages/shared/src/*.ts` in full)

### 4.1 Reading events: `GET /api/stream` (SSE)

- On every connection the server sends `event: reset` first. **Throw away all state** (`initialState()`).
- Then it sends every event of the current simulation in order as `event: game`, `data: <GameEvent JSON>`.
- Then new events arrive live. `: ping` comments every 15s keep it open.
- `EventSource` reconnects by itself after a drop. Because every connection starts with `reset` and a full history, a reconnect needs no special handling.

### 4.2 `useGame()` hook (the heart of the app)

```ts
// src/game/useGame.ts — shape, not final code
export function useGame(): {
  state: GameState;           // reduce() applied to every event since the last reset
  connected: boolean;         // false while EventSource is reconnecting
  lastEvent: GameEvent | null;// for one-shot effects (sounds, banners)
  subscribe(fn: (e: GameEvent) => void): () => void; // effects bus, fires once per NEW live event
}
```

Rules:
- One `EventSource` for the whole app (a React context provider at the root).
- Use `useReducer` with the shared `reduce`. On `reset`, set `initialState()`.
- **History versus live:** after a reset the server floods the full history. Do not play sounds, banners or announcer lines for history. Treat events as "live" only when `Date.now() - event.at < 3000`. Effects listen through `subscribe`, which applies that filter.
- Batch history: if more than ~50 events arrive within one animation frame, apply them in one `dispatch` (an action carrying an array) to avoid hundreds of re-renders.

### 4.3 Sending commands

```ts
POST /api/cmd   headers: { 'content-type': 'application/json', 'x-pin': <pin> }   body: Command
POST /api/vote  headers: { 'content-type': 'application/json' }                  body: VoteRequest
GET  /api/health → HealthResponse  (backend: 'mock' | 'server')
```

Both POSTs return `CommandResponse { ok, error? }`. Status 401 means a wrong PIN. Never assume a command worked. The screen changes only when the resulting event arrives over SSE.

### 4.4 Phases you must render

| `phase` | Meaning | Panel shows |
| --- | --- | --- |
| `IDLE` | Between turns | Portrait idle animation, last bubble fading |
| `PLANNING` | Model is choosing a goal | "thinking…" dots; the goal's `thought` as a think bubble |
| `QUEUED` | Waiting for a browser slot | Browser area: "Waiting for a browser…" with the latest `THINKING` text. Must look intentional, not broken |
| `BROWSING` | TinyFish run live | Live iframe of `browser.streamingUrl` + caption `browser.lastStep` + site name. Before the stream URL arrives: "Opening {site}…" |
| `DECIDING` | Item found, model deciding | Found item card (name, price, image) large over the browser area, with "?" pulse |
| `COOLDOWN` | Decision made | Result stamp over the item: BOUGHT (green) or PASSED (grey); bubble with dialogue |
| `OFFLINE` | After internet shutdown | Panel dims, "NO SIGNAL" static effect, last words remain |

`browser` is cleared when a run ends; use `lastBrowser` to keep showing the last item and step after a purchase or pass.

---

## 5. Visual direction

**A retro desktop OS from the late 90s, pixel-art flavoured, built for a projector.**

- Background: teal desktop (`#0f7c7c`) with a subtle dither pattern.
- Windows: light-grey chrome (`#c0c0c0`), 2px bevelled borders (white top-left, dark-grey bottom-right), a navy title bar (`#000080`) with white Press Start 2P text, and fake minimize/maximize/close buttons that do nothing.
- Content areas: off-white (`#f4f1e8`), black text in VT323.
- Accents: money green `#2ecc40`, debt red `#ff4136`, joy yellow `#ffdc00`, stress orange `#ff851b`, event magenta `#f012be`.
- Numbers (money, day counter) in Press Start 2P, never VT323.
- Character colour tags: Chad `#ff851b`, Zen `#2ecc40`, Kevin `#0074d9`. Use them for the panel title bar stripe and log entries. **Colour follows the character `id`, not `personaId`.**
- Motion is snappy and steppy (`ease: 'steps(4)'` or short springs), not smooth corporate fades.
- Respect `prefers-reduced-motion` by turning off shakes and confetti.

Build a small `Window` component (title, children, optional title-bar colour stripe) and use it for every panel.

---

## 6. Screens

Routes (react-router): `/` → Stage, `/control` → Control, `/vote` → Vote. Unknown routes go to `/`.

### 6.1 Stage (`/`), the projector screen

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ NPC.exe ▸ SIMULATION LIVE       DAY 12 / 30      ● LIVE / ❚❚ PAUSED / REPLAY │  top bar
├─────────────────────────┬─────────────────────────┬──────────────────────────┤
│ CHAD.exe                │ ZEN.exe                 │ KEVIN.exe                │  3 CharacterPanels
│ [portrait] $601         │ [portrait] $980         │ [portrait] $742          │
│ JOY ▓▓▓▓▓░░ STRESS ▓▓▓  │ ...                     │ ...                      │
│ ┌─ live browser ──────┐ │                         │                          │
│ │ iframe / queued /   │ │                         │                          │
│ │ found item card     │ │                         │                          │
│ └─ step caption ──────┘ │                         │                          │
│ 💬 "Passive income      │                         │                          │
│    starts today."       │                         │                          │
│ 🎒 3 items              │                         │                          │
├─────────────────────────┴─────────────────────────┴──────────────────────────┤
│ WORLD ACTIVITY (newest on top, last 8)                     │ WEB EVIDENCE      │
│ D12 Kevin bought Inflatable T-Rex for $199.99              │ 14 pages opened   │
│ D12 WORLD EVENT: Rent is due                               │ 9 prices verified │
│ ...                                                        │ 6 sites           │
└────────────────────────────────────────────────────────────┴───────────────────┘
```

(Emoji in the sketch are placeholders. Use pixel icons or plain text.)

Components and behaviour:

- **Top bar:** title, `DAY {day} / {totalDays}`, status pill. `mode === 'replay'` shows a large, unmissable **REPLAY** badge for the whole run, because a replay must never be passed off as live. A small red dot appears when `connected` is false ("reconnecting…"). `status === 'idle'` shows "Waiting for the simulation to start".
- **CharacterPanel** (one per `CHAR_IDS`, always in order chad, zen, kevin):
  - Title bar `CHAD.exe`. If `personaId !== id`, add a flashing tag `PERSONALITY: ZEN`.
  - Portrait: DiceBear `pixelArt` with `PERSONAS[personaId].avatarSeed` (so a swap visibly changes the face; animate the change with a glitch effect). Mood: joy ≥ 70 bounce, stress ≥ 70 shake, `OFFLINE` greyscale.
  - Money: big number with `formatCents(cents)`. Counts up or down over 600ms when it changes. Red when negative. On a purchase, float a `-$199.99` that drifts up and fades.
  - StatBars: JOY, STRESS, CONFIDENCE (0–100), chunky segmented pixel bars.
  - BrowserView: see 6.1.1.
  - Bubble: `bubble.text` in a speech bubble (`say`), cloud (`think`) or jagged shout (`react`). Typewriter effect (~30 chars/s). Clamp to 3 lines with an ellipsis.
  - Inventory strip: last 4 item thumbnails (`imageUrl`, or a pixel box icon when missing) and a count.
  - Clicking the panel opens the **CharacterModal** (6.1.2).
- **ActivityLog:** `state.log`, newest first, last 8 visible, each line prefixed `D{day}` and coloured by `char` and tone. A new line slides in.
- **Web evidence box:** `evidence.pagesOpened`, `evidence.pricesVerified`, `evidence.sites.length`. Judges are scoring real web work, so this stays visible the whole time.
- **EventBanner:** on a live `WORLD_EVENT`, a full-width magenta banner drops in with the title and description for 4s, with a screen shake (200ms) and the event sound. Panels show each character's `REACTION` bubble as it arrives.
- **Swap moment:** on a live `PERSONA_SWAPPED`, run a 1.5s glitch/scanline effect over all three panels, then show the new personality tags. The next `SAY` lines (the server sends an inventory review) are the payoff, so make sure bubbles stay readable for at least 5s.
- **QR corner:** small QR code to `${PUBLIC_URL}/vote` with "VOTE" under it, visible only when `status === 'ended'` or the URL has `?qr=1`. `PUBLIC_URL` comes from `import.meta.env.VITE_PUBLIC_URL` (set to the laptop's LAN address at the venue), falling back to `window.location.origin`.
- **Sound unlock:** browsers block audio until a user gesture. The stage shows a small "Click to enable sound" button until clicked once.
- **End:** when `status === 'ended'`, the stage moves to the **LifeReport** view (6.1.3) automatically.

#### 6.1.1 BrowserView (the most important component)

- 16:10 box inside the panel. When `phase === 'BROWSING'` and `browser.streamingUrl` exists, render
  `<iframe src={streamingUrl} sandbox="allow-scripts allow-same-origin" allow="autoplay" referrerPolicy="no-referrer" />`.
  The TinyFish viewer needs scripts. Render the iframe at a fixed internal size (1280×800) and scale it down with a CSS `transform: scale()` computed from a `ResizeObserver`, so the page inside is readable as a "screen in a screen".
- Keep the iframe mounted for the whole run (key by `runId`). Do not remount on every re-render, or the stream restarts.
- Always overlay a caption bar at the bottom: site name + `lastStep` ("Clicking the first result"). If the stream is blank or blocked, the caption still tells the story.
- Cross-origin iframes give no reliable load error, so add a manual fallback. If no `RUN_STEP` arrived within 20s of `STREAM_URL`, show a "LIVE FEED UNAVAILABLE — following steps" placard behind the caption.
- `QUEUED`: animated "waiting for a browser slot" placard (an hourglass in pixel art) with the latest think text.
- `DECIDING` / `COOLDOWN`: the found item card (`browser.found` or `lastBrowser.found`) on top: image, name, price, site. Then the BOUGHT / PASSED stamp.
- `IDLE` with a `lastBrowser`: show the last item card dimmed. Without one: a "desktop idle" pixel scene.

#### 6.1.2 CharacterModal

A larger `Window` over the stage (Esc or a click outside closes it). Tabs:

- **Inventory:** grid of ReceiptCards. Each card shows the image, name, price, day, reason, site host, and a **"View source ↗"** link (`sourceUrl`, opens a new tab, `rel="noopener noreferrer"`). This is the "the web is real" moment in the pitch, so make it look like a receipt (monospace, dashed border, "VERIFIED ON DAY 4").
- **Decisions:** `history`, newest first, icon per `kind`.
- **Diary:** `diary` entries as handwritten-style notes (VT323, slight rotation).
- **Live browser:** the same BrowserView, larger.

#### 6.1.3 LifeReport (when `status === 'ended'`)

Three report cards side by side, revealed one at a time (Chad, Zen, Kevin, about 2s apart, with a sound each):

```
KEVIN'S LIFE REPORT        "The Dinosaur Years"            ← reports.kevin.title (if present)
Starting money  $1,000     Remaining money  $17
Happiness       100%       Financial sense  2%
Achievements    Financially Irresponsible · No Thoughts, Just Vibes · Somehow Still Happy
Biggest regret  "Should have bought the bigger trampoline."
```

- Happiness = `joy`. Financial sense = `clamp(round(100 * cents / startCents), 0, 100)`.
- Summary, title and regret come from the `LIFE_REPORT` event. Until it arrives, show "Writing life report…" with a typing animation. Never invent text.
- Achievements are computed in `src/game/achievements.ts` from state (rules below). Show at most 3, in the listed order.
- Under the cards: **"Who actually lived the best life?"**, a big QR to `/vote`, and live **VoteBars** from `state.votes`. Bars grow with motion. The leader gets a crown.

Achievement rules (show the first 3 that match, in this order):

| Badge | Rule |
| --- | --- |
| In Debt | `cents < 0` |
| Financially Irresponsible | `spentCents >= 0.8 * startCents` |
| Somehow Still Happy | `joy >= 70 && cents < 0.1 * startCents` |
| No Thoughts, Just Vibes | `joy >= 90 && passes === 0` |
| Big Spender | any item with `priceCents >= 30_000` |
| Hoarder | `inventory.length >= 5` |
| Identity Crisis | `personaId !== id` |
| Window Shopper | `passes >= 3` |
| Did Absolutely Nothing | `inventory.length === 0` |
| Stress Free | `stress <= 10` |

### 6.2 Control (`/control`), the judge's phone

Mobile-first, big thumb targets (min 56px tall), same retro styling.

- **PIN gate:** a 4-digit PIN field. Store it in `sessionStorage`. Every `POST /api/cmd` sends it in `x-pin`. On a 401, clear it and show the gate again.
- **Status strip:** day, status, connection dot, backend (`mock` / `server` from `/api/health`).
- **Run controls:** START (when idle or ended), PAUSE / RESUME (toggles by status), END (asks "End the simulation?" with an in-page confirm, not `window.confirm`). REPLAY (sends `{ type: 'REPLAY' }`, only shown when the URL has `?advanced=1`).
- **God Mode:** a grid of the 7 `WORLD_EVENTS` buttons (`button` label + one-line description). After a press, the button disables until the matching `WORLD_EVENT` arrives over SSE, or 5s pass. Show a toast with the server's `error` if `ok` is false.
- A mini read-only view of the three characters (money + phase) so the judge sees the effect of their button.

### 6.3 Vote (`/vote`), audience phones

- Three big character cards (portrait, name, title, current money). Tap one to vote: `POST /api/vote`.
- One vote per device: after voting, store `npc-voted-<simId>` in `localStorage` and show "Vote counted" plus the live VoteBars.
- Before `status === 'ended'`, voting still works (the host may open it early), but show a "Voting is open" banner.
- Works on a 360px-wide screen.

---

## 7. State helpers (`src/game/`)

- `useGame.ts`: provider + hook (4.2).
- `api.ts`: `sendCommand(cmd, pin)`, `sendVote(char)`, `getHealth()`. Typed with shared types; returns `CommandResponse` and never throws on HTTP errors.
- `selectors.ts`: `financialSense(c, start)`, `votePercents(votes)`, `leader(votes)`, `latestWorldEvent(state)`.
- `achievements.ts`: the table in 6.1.3, as pure functions, with a small unit test (`vitest`, optional) or a `console.assert` self-check in dev.

---

## 8. Effects

### 8.1 Sound map (`src/fx/sound.ts`)

| Trigger (live events only) | Sound |
| --- | --- |
| `PURCHASE` | cash register "ka-ching" |
| `PASS` | soft "bloop" down |
| `RUN_FAILED` | error buzz |
| `WORLD_EVENT` | alarm sting |
| `PERSONA_SWAPPED` | glitch/zap |
| `SIM_ENDED` | fanfare |
| `VOTE` | tiny click |
| `RUN_STARTED` | modem dial blip (short) |

### 8.2 Sound files

Load from `public/sfx/<name>.mp3` with Howler. **If a file is missing or fails to load, fall back to a generated Web Audio beep** (an oscillator with a different pitch and length per sound), so the app works with zero assets. Add a global mute toggle (key `M` on the stage).

### 8.3 Announcer

On a live `WORLD_EVENT`, read `"World event. " + title + ". " + description` with `speechSynthesis` (rate 1.05). Toggle with key `V`. Fail silently if unsupported.

### 8.4 Stage keyboard shortcuts (for the presenter)

`M` mute · `V` announcer · `F` fullscreen · `1`/`2`/`3` open Chad/Zen/Kevin modal · `Esc` close · `Q` toggle QR.

---

## 9. Mock server (`apps/web/mock/server.ts`)

A small Express app on port **8787** implementing the full contract (section 4), so the web app is built and demoed against something real. After the merge, the real server takes the same port and the web app needs no change.

- Endpoints: `/api/stream` (SSE exactly as in 4.1, including `reset`, full history on connect and `: ping` every 15s), `/api/cmd` (PIN = `process.env.CONTROL_PIN ?? '1234'`, 401 otherwise), `/api/vote`, `/api/health` (`backend: 'mock'`).
- Keeps an in-memory `GameEvent[]`, stamps `seq` (strictly increasing for the life of the process) and `at = Date.now()`, broadcasts to all clients, and runs the shared `reduce` to know the current state.
- `START` plays the **scripted scenario** below on timers. `PAUSE` / `RESUME` pause the timers. `END` jumps to the ending. `INJECT` emits the `WORLD_EVENT` plus a `REACTION` per character 1s later, with matching `STATS_CHANGED`. Rent costs everyone `-50000` cents. `personality_swap` also emits `PERSONA_SWAPPED` (Kevin ↔ Zen) and, 2s later, a `SAY` from Kevin reviewing his inventory: "Why do I own an inflatable T-Rex?" `internet_shutdown` also emits a `WENT_OFFLINE` for each character 3s later, and the scenario stops starting new turns.
- `MOCK_SPEED` env var (default 1) divides every delay, so `MOCK_SPEED=5` runs the whole script in about 1/5 of the time.
- For `STREAM_URL`, use a local page served by the mock at `/mock-browser.html?site=<site>`: a fake web page that "types" into a search box and scrolls a fake product grid, animated with CSS. Then the iframe code path is exercised for real.

**Scripted scenario** (about 4 minutes at speed 1; every event kind appears at least once):

1. `SIM_STARTED` (mode live, 30 days, 100000 cents). `DAY_TICK` every 8s.
2. All three get `GOAL_SET` within 2s of each other. Kevin and Chad get `RUN_QUEUED` then `RUN_STARTED`. Zen gets `RUN_QUEUED` and stays queued with two `THINKING` lines ("Perhaps waiting is itself the destination.") until a slot frees. **This shows the 2-slot limit.**
3. Each run: `STREAM_URL`, 3–5 `RUN_STEP`s 2s apart, then `RUN_RESULT`.
   Kevin: Inflatable T-Rex costume, $199.99 → `DECISION` BUY "Nobody will disrespect me again." → `PURCHASE` → `STATS_CHANGED` (joy +25, confidence +40) → `DIARY` → `PHASE IDLE`.
   Chad: "Dropshipping Mastery Course", $399 → BUY.
   Zen (after Chad's slot frees): free meditation retreat listing, $0 → `PASS` "I already have enough."
4. One `RUN_FAILED` for Chad (`blocked: true`, "the site showed a captcha"), then a successful retry turn.
5. Kevin buys two more ridiculous items (a fog machine $89.50 and a second smaller dinosaur $49.99) across later days.
6. Then the script waits for God Mode presses. If none come within 60s, it auto-injects `rent_due`.
7. At day 30 (or on `END`): `SIM_ENDED`, then a `LIFE_REPORT` for each character 1.5s apart (Kevin: title "The Dinosaur Years", regret "Should have bought the bigger trampoline.").

Product images in the mock: use local SVG placeholders in `public/mock/`, not external URLs.

---

## 10. Milestones and acceptance checks

These line up with the team's gates. Commit at the end of each one.

**M1, by 0:30: skeleton on mock data**
- [ ] `pnpm install` at the root works; `pnpm mock` and `pnpm dev:web` run together.
- [ ] Stage shows the top bar, three empty Windows and an activity log.
- [ ] `useGame` connects, handles `reset`, and the log fills as the scripted scenario plays.
- [ ] Events arrive live through the proxy (not in bursts). Check timestamps in the console.

**M2, by 2:00: a full Kevin turn looks right**
- [ ] CharacterPanel shows portrait, money (animated), three stat bars, phase-correct BrowserView, bubble, inventory strip.
- [ ] The iframe shows the mock browser page while `BROWSING`, scaled to fit, with the caption.
- [ ] QUEUED placard visible for Zen. Found-item card and BOUGHT/PASSED stamp work.
- [ ] Refreshing the page mid-run restores the exact same screen (history replay) without sounds firing.

**M3, by 3:15: three lives + controls**
- [ ] CharacterModal with Inventory (receipts + View source), Decisions, Diary, Live browser tabs.
- [ ] `/control` works on a phone over LAN: PIN gate, start/pause/resume/end.
- [ ] Sounds play (files or beep fallback) only for live events. Mute works.
- [ ] Web evidence box updates.

**M4, by 4:30: God Mode (feature freeze after this)**
- [ ] All 7 world-event buttons work against the mock. Banner + shake + reactions + announcer.
- [ ] Personality swap: glitch effect, portraits change, PERSONALITY tag, Kevin's inventory review bubble readable.
- [ ] OFFLINE state renders after internet shutdown (the mock should emit `WENT_OFFLINE` for each character 3s after that event).

**M5, by 5:15: endgame**
- [ ] `status === 'ended'` shows the LifeReport sequence with achievements and the "Writing life report…" state.
- [ ] `/vote` works on a 360px phone; one vote per device; bars update live on stage and phone.
- [ ] REPLAY badge shows when `mode === 'replay'`.
- [ ] Reconnect indicator shows when the mock is killed, and the screen recovers when it restarts.
- [ ] `pnpm --filter web build` passes with no TypeScript errors.

---

## 11. Merging with Member A

1. Both branches start from the same initial commit containing `packages/shared` and the root files. You work on branch `member-b`; your teammate on `member-a`.
2. The only expected conflict is `pnpm-lock.yaml`. Resolve it by taking either side, then running `pnpm install` to regenerate, and committing.
3. After merging, stop the mock and run `pnpm dev` (server on 8787, web on 5173). Run this smoke test:
   - [ ] `/api/health` reports `backend: 'server'`.
   - [ ] START from `/control` → a real `SIM_STARTED` arrives and panels fill.
   - [ ] A real TinyFish `STREAM_URL` renders in the iframe. If it is blank, check the sandbox attributes first.
   - [ ] One real purchase: money, inventory and receipt `sourceUrl` all match the real product page.
   - [ ] Inject `rent_due` and `personality_swap` from a phone.
   - [ ] END → life reports arrive from the server → vote from two phones.
4. Keep the mock in the repo. If the venue network fails, `pnpm mock` with `MOCK_SPEED=1` is a clearly labelled fallback demo. The real backup is the server's REPLAY mode, which shows the REPLAY badge.

---

## 12. Quality bar

- Nothing on the stage should ever look broken: every empty, waiting or failed state has a designed placard.
- Readable from 10 metres: test at 1920×1080 at 50% zoom in the browser. If you can't read the money and bubbles, they're too small.
- No console errors on the stage during a full mock run.
- No layout shift when bubbles or logs update (fixed heights, clamped text).
- Keep components small and named for what they show. No global CSS beyond the theme in `styles.css`.
