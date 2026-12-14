# Prompts for Member A

Pick the one that matches the tool you use. Copy everything inside the box.

---

## Option 1: Claude Code, OpenCode, Cursor, or any agent that can open the repo

Open a terminal in the `npc-exe` repo on the `member-a` branch, start the agent, and paste:

```text
You are building the backend for NPC.exe, our TinyFish hackathon project. I am Member A.

1. Read MEMBER_A_SPEC.md completely, then read every file in packages/shared/src/
   (types.ts, constants.ts, reduce.ts). That package is the frozen contract with my teammate.
2. Follow the hard rules in section 0 exactly. Only create or edit files under apps/server/.
   Never edit packages/shared, apps/web, or any root config file.
3. Before coding the TinyFish client, check the TinyFish docs linked in section 7.1 and write the
   exact field names you confirmed into apps/server/NOTES.md.
4. Work one milestone at a time (section 12). Start with Milestone 1 only.
   At the end of the milestone: run `pnpm --filter server typecheck`, show me the result of every
   checkbox in that milestone, list the files you created, and STOP. Wait for me to say "next".
5. If anything in the spec or the shared contract looks wrong or missing, do not work around it:
   write it under "Contract questions" in apps/server/NOTES.md and tell me.
6. Never print, log, or commit my API keys. Keys go only in apps/server/.env.

Begin with Milestone 1.
```

After each milestone, reply `next` (or tell it what to fix). For milestones that cost TinyFish credits, ask it to use `FAKE_BROWSER=1` first, then switch to real runs once the fake run works.

---

## Option 2: a chat AI with no repo access (ChatGPT, Gemini, Claude chat)

Paste this first, then attach or paste **MEMBER_A_SPEC.md**, **packages/shared/src/types.ts**, **constants.ts** and **reduce.ts** in the same message:

```text
You are helping me build the backend (apps/server) for NPC.exe, a TinyFish hackathon project.
I am Member A. My teammate builds the frontend separately; we share a frozen contract package.

Attached: MEMBER_A_SPEC.md (my full spec) and the shared contract files types.ts, constants.ts,
reduce.ts from packages/shared/src/. Read all of them fully before answering.

Rules:
- Only produce files under apps/server/. Import every type and helper from "@npc/shared".
  Never redefine or change anything from the shared package.
- Give me COMPLETE files, each with its full path as a heading, never partial snippets or "...rest unchanged".
- Work one milestone at a time from section 12. For each milestone, give: the files, the exact
  commands to run, and how I check each checkbox. Then stop and wait for me to paste the results.
- Where the TinyFish API field names are uncertain (section 7.1), say so and tell me what to check
  in the docs; do not guess silently.
- Never put API keys in code. Use .env and the config.ts described in the spec.

Start with Milestone 1: apps/server/package.json, tsconfig.json, .env.example, src/config.ts,
src/store.ts, src/sse.ts, src/routes.ts, src/index.ts, and scripts/tf-smoke.ts.
```

When it gives files, save them at the paths it names, run the commands, and paste back any errors.

---

## Before you start (both options)

```bash
git clone <your repo> && cd npc-exe
git checkout -b member-a
pnpm install
cp apps/server/.env.example apps/server/.env   # after Milestone 1 creates it, then add your keys
```

Things to get from the organizers or dashboards: TinyFish API key (and whether hackathon keys allow more than 2 concurrent runs), a language-model API key, and any hackathon credits.
