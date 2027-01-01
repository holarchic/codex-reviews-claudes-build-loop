# Notes

## 2027-01-01 — The repository's checks run on GitHub

Nightly run. `.github/workflows/ci.yml` runs the two commands AGENTS.md lists that need no login: `claude plugin validate .` on a pinned Claude Code, and the self-contained check on `skills/`. Each was broken on purpose and failed: an invalid `plugin.json`, and a `/Users/` path in a skill.

**Not covered:** `validate` still passes when a skill's front matter is broken YAML. The end-to-end test needs Claude Code and Codex logged in, so it stays manual.

## 2026-12-31 — 0.3.0: full builds run unattended

David's decision. Full mode stops only for a question whose answer would change the plan's structure. The rest go ahead on stated defaults, listed at landing. Changing an existing module the task needs no longer stops to ask.

**Reason:** a build started in the cloud with nobody there would wait on its first question.

**Tested** by two fresh agents given no hint about questions. A new project (plan, then build) landed on five defaults, and a vague task on existing code landed on four. Both cleared the plan and phase reviews at round 2. They ran the text before its later fixes to stopping and resuming, which no live run has exercised.

## 2026-12-31 — 0.3.0: two full review rounds, then only reds block

David's decision. Rounds 1–2 clear every red and yellow. From round 3 only a red blocks, and open yellows are listed. A red open at round 6 pauses and notifies, as does the same red surviving three fix attempts.

**Reason:** in the eval's v1 replay, defects avoided rose 17 points after the first round of fixes and 24 after the second, then stayed there through the fourth. Only 6 builds got past round 2, and those tests can't see design quality.

**Rejected:** an allowance that loosened at rounds 5 and 10 and paused at 15. It paid for rounds the replay shows adding nothing.

## 2026-12-31 — 0.3.0: pre-existing problems never block (T-004)

David's decision. Problems the phase neither introduced nor made worse are reported apart, never count, and are fixed only on request. The evidence is in the T-004 entries below.

**Tested:** a fresh agent added a feature to a small module with old faults seeded in it. Phase review ended at round 3 with one yellow listed. The same four old MEDIUM problems came up every round; none blocked and none was touched.

## 2026-12-31 — 0.3.0: known gaps left open

- `skills/codex-review/SKILL.md` § Prompt assembly, sections 0 and 2: nothing says how a second round of a standalone `--commit` or `--uncommitted` review includes the fixes. The build loop's phase review uses `--base` with a fixed SHA and is not affected.
- `git show <sha>` in the Modes table prints no patch for some merge commits. This predates 0.3.0.
- `skills/build-loop/SKILL.md` § Open questions, three rare cases: a question that interrupts step 1 resumes at step 2; an unrelated late answer during a paused review doesn't say the pause wins; and "fix attempts carry on" omits that a red sent back after three attempts starts again at zero.

## 2026-12-31 — AGENTS, SPEC, TASKS and NOTES moved into Git

David's decision, so that every repository carries its own state. The files take one fixed shape each: AGENTS.md holds rules, commands and pointers; TASKS.md opens with a status that is overwritten; NOTES.md entries stay under 120 words. The "Now" block in TASKS.md is gone, because it repeated the task list.

## 2026-11-12 — T-004 raised to P1

As shipped, the architecture pass audits standing code and blocks on it. Someone running the loop on existing code has no standing ruling to leave pre-existing findings alone. T-005 stays P2. No skill was edited here.

## 2026-11-11 — T-004 and T-005 added: what each changes

- **T-004:** block only on what the phase wrote; list the rest. It writes the operator's practice into both skills.
- **T-005:** after fixes, verify what was done about the earlier architecture findings rather than run the whole checklist again. The evidence is weaker here: the flat finding count comes from a harness with no triage and no `## Previous round` section. Its step .3 is a trial on one real phase.

No skill was edited here. The two entries below give the reasons.

## 2026-11-11 — Why T-004: the skill text and the practice disagree

The operator's loop ends in a couple of rounds because Claude triages: pre-existing findings go to the operator and are fixed only on request. That comes from Surgical Changes and the operator's ruling. `codex-review` says the opposite: an architecture finding blocks, and only the user dismisses it. An outside user gets the written rule. The pass itself stays: two of four defect gains came in rounds where only this pass blocked, so it earns its place.

## 2026-11-11 — Evidence for T-004 and T-005 from the eval's v1 records

From `eval/results/replay-addendum.md` in [do-llm-reviews-improve-code](https://github.com/holarchic/do-llm-reviews-improve-code):

- Run with no human, the architecture pass blocked in 51 of 51 reviews and raised as many findings in round 5 as in round 1 (a median of 8, then 7).
- 243 of 384 of its HIGH or MEDIUM findings (63%) cite a line the build never wrote. In the first review of a feature phase 77% are on the build's own lines; on a small change to large modules, 12%.
- Each fix touches more modules, and the pass reads every touched module in full, so its scope grows round by round.

## 2026-10-31 — 0.2.1: `eval/` extracted to its own repo; this repo is the plugin only from here

`eval/` left with its history for [do-llm-reviews-improve-code](https://github.com/holarchic/do-llm-reviews-improve-code). `skills/` was copied there too, as a pinned subject.

Here: `eval/` removed; README, CONTRIBUTING and ARCHITECTURE point at the new repo; SPEC 0.7.0 drops the eval sections (they live in the new SPEC). `27c2420..ad0c329` and tag `v0.2.1` pushed.

## 2026-10-23 — The measurement work gets its own repo; this one stays the plugin

SPEC Objective updated (0.6.0). README rewritten and CONTRIBUTING.md added.

## 2026-10-21 — 0.2.0: Basis rule, prompts on stdin, dead-run handling

Plan review GREEN at round 3; phase review GREEN at round 3 on both passes. Tag `v0.2.0` (52edc6a).

- `codex-review` passes prompts on stdin.
- It reruns a dead run (no verdict) once, then surfaces it.
- It requires a `Basis:` for every HIGH/MEDIUM finding; an uncited one counts as LOW.

Fresh-agent end-to-end runs of the new skills passed: landed in 2 review rounds, and the dead-run cases behaved.

## 2026-10-21 — 0.1.1: Codex effort pinned to high

`model_reasoning_effort=high` is pinned in the `codex-review` skill. Pushed as 5828f98.

## 2026-10-20 — First public push

One commit (df3a4e0), main only. `plugin.json` keeps `version: 0.1.0` — bump it on every release or users stay pinned.

## 2026-10-20 — Second end-to-end run; skill renamed build → build-loop

On a scratch CLI (36 tests), plan review caught a CSV row-swallowing bug and permissive Decimal parsing; both phase passes independently caught an eager-read contract break. ~28 min Codex. Fixes: commit rules, one SPEC bump per phase, LOWs never block, post-GREEN edits re-enter step 7, symbol refs instead of line numbers. The skill was renamed so that the bare `/build-loop` works.

## 2026-10-20 — First end-to-end runs on a greenfield CLI; fixes applied

Fresh agents ran plan then build on a scratch duplicate-finder CLI (~180 LOC, 23 tests). The plan review caught a partial-delete crash with no record of what was deleted; the architecture pass caught a duplicated survivor rule and output-line forgery. The correctness pass found nothing. Codex time was ~18 min of a ~28 min run. ~25 skill gaps fixed: greenfield doc check, open questions, commit rules, docs as the plan's last chunk before review, `-o` verdict capture, re-run rules, LOWs non-blocking. Codex: YELLOW → YELLOW → GREEN.

Open: whether throwaway spikes skip the loop.

## 2026-10-20 — Slimmed doc set to SPEC + ARCHITECTURE + per-phase plan file

Dropped the AGENTS/STATUS/NOTES/TASKS bootstrap: the loop reads and writes only what it needs. The plan file now carries SHA, chunks, verdicts, rulings and dead ends, with an explicit status lifecycle and resume; durable items promote to SPEC at landing. Codex: YELLOW → YELLOW → GREEN.

## 2026-10-20 — Extracted build + codex-review into a self-contained plugin repo

Removed both skills' outside dependencies, folded the general code and quality rules into the build skill, and added doc bootstrap with templates. `codex-review` no longer pins a model.

Templates are named `*.template.md`, because Codex would load a `templates/AGENTS.md` as a real AGENTS.md.
