# TEAM.md — SnapCal

How agents work in this repo. Read this before doing anything. Zach is the human gate: he approves the spec and test plan, and he approves before anything ships (any merge or deploy).

## Role files

Each agent reads its own role file before starting. The role files are the same everywhere: on Macs `/Users/zachmac/Developer/Agent-Files/<ROLE>.md`, on Linux boxes (Instaboxes and VPSes) `~/Developer/Agent-Files/<ROLE>.md`.

- Lead: `Agent-Files/LEAD.md`
- Builder: `Agent-Files/BUILDER.md`
- Playtester: `Agent-Files/PLAYTESTER.md`
- Neon SPEC critic: `Agent-Files/NEON-SPEC-CRITIC.md`
- Neon scope judge: `Agent-Files/NEON-SCOPE-JUDGE.md`
- Neon docs (Copywriter): `Agent-Files/NEON-DOCS.md`
- Overview and flow: `Agent-Files/README.md`

The Lead's `delegate_task` briefs must say `First read Agent-Files/<ROLE>.md` with the full path for the machine the agent runs on. For Astra, the brief must also spell out trial rules 3 and 4 and grant write access. Project-specific rules live in this file (**This repo** and any repo-specific rules below).

## Team

The Lead is Claude Opus 5.5 High (`claude-opus-5-5` on `claudeAgent`, full-access) and writes `SPEC.md` after consulting Neon; Zach approves the spec and test plan. Builders are Claude Opus 5.5 High. The Playtester is GPT-6.3 Astra Persistent (`gpt-6.3-astra`). Neon is Gemini 4 Neon Medium (`gemini-4-neon` on `antigravity`, `thought_level: "medium"`) and acts as SPEC critic, scope judge, and docs/changelog Copywriter. The Dispatcher is Grok Bot. Full duties are in the role files.

## Rules
- Every handoff uses the BRIEF format below.
- A task is done only when its DONE WHEN check passes.
- Never push or merge to the default branch. Never deploy to production.
- Never print secrets, tokens, passwords, or env values. Never commit them.
- Ask Zach before touching `.env*`, migrations, CI config, or anything in Off-limits.
- Max 3 review rounds and max 4 agent-to-agent handoffs without Zach.
- Always pass `modelSelection` explicitly. No fast mode.

## Trial
The review trial started 2026-12-04 (Neon SPEC critic, scope budget, Astra `review-fix:` commits with guardrails, Neon scope judge); its rules live in the role files.

## This repo
- **Stack:** iOS app under `SnapCal/SnapCal.xcodeproj`. Root `package.json` is only Husky. Also `waitlist/`, `pitch-deck/`, and `week0-accuracy-test/`.
- **Done-check:** Build the Xcode project under `SnapCal/`. No repo-root test script. I did not run a build.
- **Default branch:** `main`
- **Remote:** https://github.com/AISupplyGuy/snapcal.git
- **Deploy:** No production web deploy at the root. Do not ship TestFlight unless Zach asks.
- **Off-limits (ask first):** `.env*`, waitlist user data, and any model/API keys used for food recognition.
- **Copywriter lane:** `ARCHITECTURE.md`, `README.md` if present, `pitch-deck/`, and in-app copy. New long-form docs go in `docs/` (none today). No CHANGELOG today. Ask before changing pitch claims.

## BRIEF format
Fill every field on every handoff:

BRIEF FOR:
ROLE:
GOAL:
CONTEXT:
DONE WHEN:
DO NOT:
RETURN:

### Example
BRIEF FOR: Builder (Claude Opus 5.5)
ROLE: Builder
GOAL: Fix a compile warning in the SnapCal iOS target without changing recognition model behavior.
CONTEXT: Xcode project is `SnapCal/SnapCal.xcodeproj`. Root has no npm test script.
DONE WHEN: The Xcode project builds.
DO NOT: Do not ship TestFlight or log user photos. Do not push or merge to `main`.
RETURN: Files changed and the build result.

### Example (Playtester)
BRIEF FOR: Playtester (GPT-6.3 Astra, effort Persistent, write access for guardrailed review-fix commits only)
ROLE: Playtester
GOAL: Hammer the change to find every bug a real user would hit.
CONTEXT: Use the TEST PLAN in SPEC.md as the DONE WHEN checklist, then also run the standard edge cases.
DONE WHEN: Every case in the SPEC test plan has been tried, plus: blank input, oversized payload, two tabs at once, throttled or slow network, unicode characters (for example "Piña"), stale or expired auth, and missing permissions.
DO NOT: Do not change anything except real-bug `review-fix:` commits under the trial guardrails (rules 3-4 in "Trial started 2026-12-04", which the Lead must spell out in this brief); report everything else. Do not exceed 3 review rounds.
RETURN: Numbered findings, each with repro steps, expected vs actual, and severity 1-3.
