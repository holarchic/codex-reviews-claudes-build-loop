---
version: 0.8.0
updated: 2026-12-31
---

# codex-reviews-claudes-build-loop — Spec

## Objective

A Claude Code plugin that makes Claude build spec-first and gates every plan and every finished phase on an independent Codex review against one fixed architecture rubric — for developers with Claude Code and Codex CLI.

The harness that measures the loop is a separate project, [do-llm-reviews-improve-code](https://github.com/holarchic/do-llm-reviews-improve-code); this repo is its first test subject, pinned there as a `skills/` snapshot.

## Non-goals

- No reviewer other than Codex CLI, and no fallback reviewer.
- No hooks, scripts or enforcement code — the plugin is markdown skills only.
- No task queue, status file or session log — the docs are SPEC, ARCHITECTURE and one plan file per phase.
- No PR-bot or CI review service.
- No autonomous multi-agent orchestration or parallel worktrees.

## User Interface

- `/build-loop plan` — doc check, read SPEC, write `plans/<phase>.md`, stop with open questions and the next command.
- `/build-loop build` / `/build-loop implement` — the full loop; resumes an in-flight plan.
- `/codex-review` — on demand: `--uncommitted`, `--base <ref>`, `--commit <sha>`, `plan <path>`.
- Plugin install namespaces commands (`/codex-reviews-claudes-build-loop:build-loop`); the bare `/build-loop` works unless another command claims it. Manual install: copy both skill folders side by side into `~/.claude/skills/`.

## Data Model

- **SPEC.md** — the target project's contract (8 sections).
- **ARCHITECTURE.md** — the target project's as-built structure.
- **plans/<phase>.md** — Status (`drafting` while a question holds up an unfinished plan, then `planning → reviewing → building → phase-review → landed`), phase-start SHA, SPEC changes, open questions, chunk checklist ending in the docs chunk, review verdicts per round, log.
- **Verdict block** — `VERDICT: GREEN|YELLOW|RED`, numbered issues with `file:line` and a `Basis:` (the requirement or rubric rule broken), claims/concerns/constraints checked.

## Approach

- Two skills in one plugin: `build-loop` (the loop, rules, templates) and `codex-review` (prompt assembly, two-pass review, iteration loop).
- One rubric file, `skills/build-loop/references/code-architecture-rules.md`, read by both.
- Codex runs `codex exec` read-only with the assembled prompt from a temp file; the verdict is read from `-o`, never stdout.
- The plan file carries all phase state, so a fresh session resumes mid-phase.

## Decisions

- In the context of an independent review gate, facing a fresh Claude reviewer sharing the builder's blind spots, we chose Codex as a required reviewer with no fallback, to achieve two different reviewers, accepting that users without Codex can't run the loop.
- In the context of distribution, facing adopters with no workspace scripts, we chose markdown-only skills with no hooks, to achieve zero-install adoption, accepting that discipline is prompt-enforced, not mechanically blocked.
- In the context of project docs, facing a larger six-document set, we chose SPEC + ARCHITECTURE + a per-phase plan file, to achieve what the loop reads and writes and nothing more, accepting no cross-phase history beyond git and landed plans.
- In the context of builder and reviewer standards, facing drift between copies, we chose one shared rubric file read by both skills, to achieve identical enforcement from both sides, accepting that the skills must be installed side by side.
- In the context of code review, facing opposite error costs for bugs and architecture, we chose two passes — precision-tuned correctness over the diff, recall-tuned architecture over full touched modules — to achieve low noise on bugs and high recall on structure, accepting two Codex runs for the first review and after every code or contract change.
- In the context of review termination, facing builder and reviewer both drifting to "acceptable", we chose externally graded exits (GREEN on re-run, user ruling, or a 5-round cap), to achieve a gate the builder can't self-pass, accepting extra rounds. *superseded 2026-12-31*
- In the context of review termination, facing unattended runs that stall at a fixed cap or on the first RED, we chose two rounds that clear everything, then rounds where only a red blocks, a pause if a red is open at round 6, and a pause when the same red survives three fix attempts, to achieve runs that finish without the user while a red never passes, accepting that a review can pass with listed MEDIUM findings.
- In the context of the architecture pass on existing code, facing findings on code the phase never wrote, we chose to report pre-existing problems apart and never block on them, to achieve a review that ends on the phase's own work, accepting that known debt stays until the user asks for it.
- In the context of the slash command, facing plugin namespacing, we chose the skill name `build-loop`, to achieve a bare `/build-loop` that doesn't collide with an existing `/build-loop`, accepting a longer word.
- In the context of passing prompts to Codex, facing argument-length limits, shell quoting and process lists that show every argument, we chose the prompt file on stdin (`codex exec … -`), to achieve prompts of any size kept out of `ps`, accepting one more redirection in the snippet.
- In the context of reviewer runs that die mid-way, facing a missing verdict being read as no findings, we chose to treat a run without a verdict file or Codex's completion line as dead — rerun once with a narrower scope, then surface — to achieve no silent gaps in the gate, accepting one extra run.
- In the context of review rounds that never converge, facing findings outside the contract (unrequested hardening, unspecified edge cases), we chose to require every HIGH/MEDIUM finding to cite its basis — a requirement or a numbered rubric rule — and to read an uncited one as LOW, to achieve rounds that end on the contract, accepting that a real but uncited problem must be argued for in the next round.
- In the context of open questions in full mode, facing runs with nobody there to answer, we chose to stop only for a question whose answer would change the plan's structure and to run the rest on stated defaults listed at landing, to achieve builds that finish unattended, accepting that the user may correct a default after the fact. Questions can still be settled first with plan-only mode.

## Acceptance Criteria

| Criterion | Measurement | Pass |
|-----------|-------------|------|
| Plugin validates | `claude plugin validate .` | Exit 0 |
| Plan-only handoff | Fresh agent, greenfield scratch repo, `/build-loop plan` | Plan file `planning`, clean tree, summary + open questions + next command, no SPEC edits |
| Full loop lands | Fresh agent continues with `/build-loop build` | Plan `landed`, plan review + both phase passes cleared under the exit rule, tests pass, clean tree |
| Resume | Kill the session mid-build, start a new one | Continues at the first unchecked chunk with the recorded SHA |
| Codex required | `codex` off PATH | Stops at the first review step with install/login instructions |
| Self-contained | `git grep` in `skills/` for paths outside the repository | No hits |
| Public identity | Author/committer scan + content scan | Only `David` / `@holarchic` |
| Dead reviewer run | Review whose `-o` file is missing or whose log lacks Codex's completion line | Rerun once with a narrower scope; a second dead run is surfaced, never read as GREEN |
| Convergence rule | HIGH/MEDIUM finding without a `Basis:` line | Treated as LOW: does not block, listed when the phase lands |
| Exit rule | Fresh agent applies the skill to round-by-round findings on both sides of each threshold | Continues, fixes or pauses as the table in `codex-review` § Iteration loop says |
| Pre-existing problem | Review a change to a file with an older violation | Listed under `PRE-EXISTING`, not counted, not fixed unasked, reported when the phase lands |
| Open question, nobody there | Fresh agent runs full mode on a task that leaves non-blocking choices open, with no instruction about them | Runs to landing without waiting; each default is in the plan and the landing report |
| Repeated red | The same red is still there after a third fix attempt | Pauses and notifies at that round; no further rounds until the user decides |

## Failure Modes

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Codex missing or logged out | No review possible | Stop at the first review step; tell the user to install and `codex login` |
| Diff too large for the reviewer's context | Codex run aborts mid-review | Largest-context model; chunk standing-code review to ≤~4K LOC per run |
| Reviewer and builder never converge | Endless rounds | Only reds block from round 3; pause and notify if a red is open at round 6, or when the same red survives three fix attempts |
| Verdict parsed from stdout | Template placeholder read as the verdict | Read only the `-o` file |
| Session dies mid-phase | Lost progress or a skipped gate | Plan file status + ticks committed with each chunk; resume rules per status |
| Reviewer pushes changes into correct code | Regressions | Builder checks each finding's claim before fixing; tests run per chunk |
| Codex CLI flags change | Invocation breaks | One invocation section to update; `codex --version` check in the skill |
| Reviewer run dies without a verdict | A gap read as "no findings" | Dead-run check on the `-o` file and Codex's completion line; rerun once narrower, then surface |
| Reviewer raises findings outside the contract | Rounds never converge; code grows | `Basis:` required for HIGH/MEDIUM; uncited findings count as LOW |
