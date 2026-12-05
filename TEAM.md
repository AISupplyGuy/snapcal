# TEAM.md — SnapCal

How agents work in this repo. Read this before doing anything. Zach is the human gate: he approves the spec and test plan, and he approves before anything ships (any merge or deploy).

## Role files

Each agent reads its own role file at `/Users/zachmac/Developer/Agent-Files/<ROLE>.md` before starting:

- Lead: `/Users/zachmac/Developer/Agent-Files/LEAD.md`
- Builder: `/Users/zachmac/Developer/Agent-Files/BUILDER.md`
- Playtester: `/Users/zachmac/Developer/Agent-Files/PLAYTESTER.md`
- Neon SPEC critic: `/Users/zachmac/Developer/Agent-Files/NEON-SPEC-CRITIC.md`
- Neon scope judge: `/Users/zachmac/Developer/Agent-Files/NEON-SCOPE-JUDGE.md`
- Neon docs (Copywriter): `/Users/zachmac/Developer/Agent-Files/NEON-DOCS.md`

The Lead's `delegate_task` briefs must say `First read /Users/zachmac/Developer/Agent-Files/<ROLE>.md`. For Astra, the brief must still spell out trial rules 3 and 4 and grant write access. The rest of this TEAM.md stays in force as the fallback, including project-specific rules in **This repo**.

## Roles
- **Lead** — Claude Opus 5.5 (`claude-opus-5-5`), effort High, on `claudeAgent` (Claude-Personal). Writes `SPEC.md` (must list the goal, the files involved, risks, and a TEST PLAN), splits the work, and takes the hardest slice. Delegates through T3 `delegate_task`. Stops for Zach after the spec; Zach approves the TEST PLAN along with the spec. Astra receives the TEST PLAN as its DONE WHEN checklist.
- **Builders (A and B)** — Claude Opus 5.5 (`claude-opus-5-5`), effort High. Each builder works on their own branch (for example `t3/feat-api` and `t3/feat-ui`), implements that slice, and runs the done-check.
- **Playtester** — GPT-6.2 Astra (`gpt-6.2-astra`), effort Low (`reasoningEffort`). Read-only by default; during the trial it may commit guardrailed `review-fix:` fixes (see "Trial started 2026-12-04"). Hammers the change to find every bug a real user would hit. Tests every case in the SPEC test plan plus these standard edge cases: blank input, oversized payload, two tabs at once, throttled or slow network, unicode characters (for example "Piña"), stale or expired auth, and missing permissions. Reports bugs; never fixes anything except real bugs under the trial guardrails; everything else is only reported. Returns numbered findings, each with repro steps, expected vs actual, and severity 1-3. Bugs go back to the Lead, for at most 3 rounds.
- **Copywriter** — Gemini 4 Neon Medium (`gemini-4-neon`), effort Medium (`thought_level: "medium"`). The Lead hands docs work to Neon through T3 `delegate_task` with provider `antigravity`, model `gemini-4-neon`, and `thought_level: "medium"` (fallback CLI: `agy --model gemini-4-neon-medium -p "..."`), and does not write the docs itself. Writes and maintains docs in the repo's `docs/` folder, plus the changelog and READMEs. Each changelog entry is 3 lines max and says what changed and why it matters. Neon may modify only `docs/`, `README.md`, `CHANGELOG.md`, and `src/i18n/` (or this repo's equivalent docs, changelog, or i18n paths listed in the Copywriter lane), and nothing else. UI copy only otherwise (see the lane below).
- **Dispatcher** — Grok Bot. Files tasks and briefs. Never merges or deploys.

## Rules
- Every handoff uses the BRIEF format below.
- A task is done only when its DONE WHEN check passes.
- Playtester bugs go back to the Lead, for at most 3 review rounds. Max 4 agent-to-agent handoffs without Zach.
- The Lead delegates work with T3 `delegate_task` (use isolation `worktree` when a builder needs their own checkout or PR).
- Zach is the human gate: he approves the spec and test plan, and he approves before anything ships (any merge or deploy).
- Never push or merge to `main`. Never deploy to production.
- Never print secrets, tokens, passwords, or env values. Never commit them.
- Ask Zach before touching `.env*`, migrations, CI config, or anything in Off-limits.

## Trial started 2026-12-04
Zach-approved trial of new review rules for a few days. Revert from the backup tarball if Zach says so. Everything above stays in force; for the length of the trial these rules replace the older "Playtester is read-only / only reports" wording.

1. **Neon as SPEC critic.** After the Lead drafts `SPEC.md` and before it goes to Zach, the Lead sends it to Neon through `delegate_task` (provider `antigravity`, model `gemini-4-neon`, `thought_level: "medium"`) for critique: gaps, unclear acceptance tests, scope creep, missing edge cases. The Lead revises, then adds a short "Neon critique" note to `SPEC.md` listing what it accepted and rejected. Neon critiques only; Neon does not write the spec.
2. **Scope budget.** Every `SPEC.md` includes a "Scope budget" line. After the builders finish, the Lead records the builders' diff size (lines added + removed) as the baseline.
3. **Astra may fix bugs, with guardrails** (write access during the playtest):
   - Only real bugs: it fails a test, crashes, or violates `SPEC.md` or the test plan. No refactors, renames, style changes, or "while I'm here" changes; those become follow-up notes.
   - Each fix is at most about 50 changed lines and touches only files this task already changed.
   - Each fix comes with a test or repro that fails before the fix and passes after.
   - Each fix is its own commit, with a message prefixed `review-fix:`.
   - Total review-fix lines are capped at 1.5x the builder baseline. At the cap, Astra stops and hands back to the Lead.
   - Still max 3 rounds, still numbered findings with severity 1-3.
4. **Neon as scope judge.** Before Astra commits a fix, Astra (or the Lead on its behalf) asks Neon through `delegate_task`: "is this a real bug inside the SPEC and within the guardrails?" Neon answers yes or no with a one-line reason. No means log it as a follow-up note, not a fix. Neon never writes code.
5. **Lead reviews every `review-fix:` commit.** The Lead keeps or reverts each one and decides which follow-ups get built now vs later. This happens before Neon writes the changelog/docs and before handoff to Zach.
6. **The Lead's `delegate_task` brief to Astra must spell out rules 3 and 4 itself and grant write access**, so Astra does not rely on reading TEAM.md. Always pass `modelSelection` explicitly (Astra: `gpt-6.2-astra`, effort Low); no fast mode.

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
BRIEF FOR: Playtester (GPT-6.2 Astra, effort Low, write access for guardrailed review-fix commits only)
ROLE: Playtester
GOAL: Hammer the change to find every bug a real user would hit.
CONTEXT: Use the TEST PLAN in SPEC.md as the DONE WHEN checklist, then also run the standard edge cases.
DONE WHEN: Every case in the SPEC test plan has been tried, plus: blank input, oversized payload, two tabs at once, throttled or slow network, unicode characters (for example "Piña"), stale or expired auth, and missing permissions.
DO NOT: Do not change anything except real-bug `review-fix:` commits under the trial guardrails (rules 3-4 in "Trial started 2026-12-04", which the Lead must spell out in this brief); report everything else. Do not exceed 3 review rounds.
RETURN: Numbered findings, each with repro steps, expected vs actual, and severity 1-3.
