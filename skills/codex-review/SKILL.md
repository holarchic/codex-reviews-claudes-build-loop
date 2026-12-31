---
name: codex-review
description: "Run Codex CLI as the independent reviewer over code OR plans. Codex is required — no fallback reviewer. Assembles structured prompts with project context + load-bearing claims + the bundled Code Architecture rubric (Karpathy 4 + 40 primitives + Cloudflare-style exclusions). Code review runs two passes (correctness over the diff, architecture over full touched modules). Returns a structured GREEN/YELLOW/RED verdict with file:line refs. Modes: /codex-review (code, auto-detect scope), /codex-review --uncommitted, /codex-review --base <branch-or-sha>, /codex-review --commit <sha>, /codex-review plan <path>. Called by the build-loop skill at Build Loop steps 5 and 7."
---

Codex is required: no installed and logged-in Codex, no review — stop and tell the user. Never substitute a Claude reviewer.
Every prompt: project context + load-bearing claims + specific concerns + bundled rubric + structured verdict format.
The reviewer is read-only: Codex on the host runs `--sandbox=read-only`; bypass only inside a container.
Editing in response to a verdict is not "addressed" — re-invoke until the exit rule says continue.
Open reds never pass. Rounds 1–2 clear everything; from round 3 only reds block. Pause and notify if a red is open at round 6, or when the same red survives three fix attempts.
Problems the change didn't cause are reported apart and never block.
Plans reviewed BEFORE execution, code reviewed AFTER implementation.

# Codex Review

An external second-opinion reviewer for plans (pre-execution) and code (post-implementation). The builder cannot grade its own work — self-grading drifts toward "acceptable". This skill makes the grade come from outside.

The rubric is `../build-loop/references/code-architecture-rules.md`, relative to this skill's base directory — the same file the `build-loop` skill builds against. Builder and reviewer apply the same rules from opposite ends.

## Reviewer: Codex, required

The loop rests on two independent reviewers: Claude builds, Codex grades. A different model family is the point — it catches what the builder's own blind spots hide. A Claude subagent shares those blind spots, however fresh its context, so it is not a substitute.

Before the first review in a session, check:

```bash
command -v codex && codex login status
```

If either fails, **stop** and tell the user: install Codex CLI (`npm i -g @openai/codex`) and run `codex login`. The review step stays blocked until it passes; never skip it or grade the work yourself.

## Modes

All Codex modes use `codex exec`, not `codex review`: `codex review` makes `--base` / `--commit` / `--uncommitted` mutually exclusive with a custom prompt, which would strip the rubric. The skill embeds the diff-fetch commands in the prompt; the reviewer runs them before applying the rubric.

| Invocation | Reviews | Diff fetch (embedded in prompt) |
|---|---|---|
| `/codex-review` | **Auto-detect** (see below) | Resolved per auto-detect |
| `/codex-review --uncommitted` | Staged + unstaged + untracked | `git diff HEAD && git diff --cached && git ls-files --others --exclude-standard` |
| `/codex-review --base <ref>` | All changes vs ref | `git diff <ref>..HEAD` + `git log --oneline <ref>..HEAD` |
| `/codex-review --commit <sha>` | One commit | `git show <sha>` |
| `/codex-review plan <path>` | Plan markdown file | Reviewer reads the file directly |
| `/codex-review plan` | Most recent `plans/*.md` modified this session | Reviewer reads the file directly |

### Scope resolution (no flag)

The build-loop skill commits each chunk, so by review time the changes are usually in HEAD and `--uncommitted` would see an empty diff:

1. `git status --short` non-empty → `--uncommitted`.
2. Else → `--commit HEAD`.

Phase-level scope is passed explicitly: the build-loop skill captures the phase-start SHA and calls `--base <sha>`.

## Prompt assembly — code review

Assemble these sections IN THIS ORDER. Don't skip sections; write "None" or "N/A" when empty — the reviewer needs the structure to see what the builder considered.

### 0. What to review

```markdown
## What to review

Run the following commands (read-only) and read the output in full before applying the rubric:

<diff-fetch commands for the scope>

<For --uncommitted: "`git ls-files --others` lists untracked files by name only — read each one in full; they are in scope for both passes.">

Base commit: <SHA of the commit the change starts from: `<ref>` for --base, `<sha>^` for --commit, `HEAD` for --uncommitted; "none, all code is new" for a root commit>. Code already there is context, not the subject of this review.

Apply the rubric below. Do not modify any files. Review only.
```

### 1. Header

```markdown
# Post-implementation review of <feature/phase/chunk name>

<1-3 sentences: what was implemented, plan reference, prior plan-review verdict if any.>
```

### 2. Commits to review

`git log --oneline <base>..HEAD` output.

### 3. Final state

```markdown
## Final state

- <N> tests pass (was <M>; +<delta> new)
- <linter command> clean
- <any invariant verified: schema version, dataset hash, public signature>
```

### 4. Load-bearing claims to verify

The most important section. The substantive assertions the implementation depends on, each something that COULD be wrong. Point at code by `file` + symbol (`loader.py::parse_row`); add line numbers only for spans a symbol can't name — symbols survive fixes between rounds, line numbers don't.

```markdown
## Load-bearing claims to verify

1. **<Claim name>** — <what's asserted>. Check `<file:line>`.
2. **<Claim name>** — <what's asserted>. Check `<file:line>` and `<file:line>`.
```

Good claims: "Legacy code path is byte-identical. Check `src/resolver.rs:485-495`." · "All 10 call sites switched — verify with `rg '\bresolve\(' src` against the plan table." · "Sidecar symbol/filename mismatch is rejected; test `load_rejects_sidecar_symbol_filename_mismatch`."

### 5. Specific concerns (fresh-eye spots)

Where the builder is LESS confident. Lettered (A/B/C) to keep them distinct from claims.

### 6. Hard constraints

What MUST NOT have regressed — test counts, lint clean, pinned invariants, public API signatures.

### 7. Rubric — two passes

Code review is **two separate reviewer runs**:

- **Correctness pass:** scope = the diff. Sections 0–6 + the rules file + **Profile A**.
- **Architecture pass:** scope = the FULL touched modules. Sections 0–6 + the rules file + **Profile B**; in section 0, instruct the reviewer to read each touched module in full, not just the diff.

Read the rules file into the prompt as bytes — never retype it from memory:

```bash
RULES="<this skill's base directory>/../build-loop/references/code-architecture-rules.md"
# each pass prompt = <sections 0-6> + "$(cat "$RULES")" + <Profile A | Profile B> + <section 8>
```

### 8. Verdict format

```markdown
## Verdict format

RESPOND IN THIS EXACT FORMAT. First line MUST start with `VERDICT:`. No prose before it.

VERDICT: <GREEN | YELLOW | RED>
SUMMARY: <one-sentence headline finding>

ISSUES:
<GREEN: "None" or LOW observations only. YELLOW/RED: numbered.>

1. [<HIGH | MEDIUM | LOW>] <file>:<line> — <issue>
   Basis: <requirement broken (SPEC § or criterion, plan step, a hard constraint in this prompt, the user's task) or rubric rule by name> — <how this code breaks it>
   Fix: <concrete code or design change>

Every HIGH or MEDIUM issue needs a `Basis:` naming the requirement it breaks (SPEC section or acceptance criterion, plan step, the user's task) or the rubric rule it violates (by name), and how. A HIGH or MEDIUM without one is read as LOW.

PRE-EXISTING:
<Problems the change neither introduced nor made worse, in the same format as ISSUES with their own numbering, or "None". Check against the base commit named in "What to review". They never affect the VERDICT or SUMMARY. A problem the change caused in code it didn't touch, such as a caller it broke, goes under ISSUES.>

CLAIMS CHECKED:
1. <claim name> — ✓ verified | ✗ failed | ⚠ partial: <note>

CONCERNS CHECKED:
A. <concern name> — <clean | flagged-issue-N | note>

CONSTRAINTS VERIFIED:
- <constraint> — ✓ holds | ✗ violated: <note> | ⚠ trusting reporter's claim — needs operator verification: <why>

If you can verify a constraint mechanically (read files, rg, git history), use ✓ or ✗. If it needs a build or test run your sandbox can't do, mark ⚠ trusting reporter's claim — never ✓ from the diff alone.

LOW-priority notes (optional):
- <observation>

Priority: HIGH blocks ship · MEDIUM should be fixed, and the builder's exit rule decides whether it can wait · LOW could defer.
```

## Prompt assembly — plan review

### 1. Header

```markdown
# Plan review: <plan file path>

<1-3 sentences: what the plan is for, what triggered it, what phase it follows.>

## Plan

Read: `<path/to/plan.md>` (relative to the project root, your working directory). Also read SPEC.md and spot-check any code the plan cites. Do not modify any files.
```

### 2. Context

```markdown
## Context

- **What this plan changes:** <one paragraph>
- **Explicit non-goals:** <list>
- **Preconditions:** <list>
- **What it enables downstream:** <list, if relevant>
```

### 3. Assumptions and tradeoffs

The high-value section for plan review.

```markdown
## Assumptions and tradeoffs

### Assumptions
1. **<Assumption>** — <what's assumed>. Risk if wrong: <consequence>.

### Tradeoffs considered
1. **<Decision>** — chose <A> over <B> because <reason>. Reversal cost: <high/medium/low>.
```

### 4. Open questions

```markdown
## Open questions for review

A. <Question the builder couldn't resolve>. Plan picks <answer>; is this right?
```

### 5. Plan rubric

```markdown
## Plan rubric

**Soundness:** Are the assumptions plausible? Is the tradeoff framing right, or is an option missing? Any hidden assumptions?
**Scope:** Scoped to what was asked, or accreting speculative work? What could be deferred? Is there a smaller version that ships value sooner?
**Completeness:** Missing steps (preconditions, postconditions, rollback)? Is verification accounted for at each step? Is "done" defined?
**Risks:** What could go wrong that the plan doesn't address? Are external dependencies explicit? Is there a rollback path if execution fails partway?
**Spec alignment:** Does the plan match SPEC.md — and does it update SPEC (Decisions, Acceptance Criteria, Failure Modes) before building?

**Exclusions (do NOT flag):**
- Theoretical risks requiring unlikely preconditions
- Style preferences without measurable impact
- Suggestions that expand scope beyond the request
```

### 6. Verdict format

```markdown
## Verdict format

RESPOND IN THIS EXACT FORMAT. First line MUST start with `VERDICT:`.

VERDICT: <GREEN | YELLOW | RED>
SUMMARY: <one-sentence headline finding>

PLAN EDITS:
<GREEN: "None". YELLOW: numbered.>
1. [<HIGH | MEDIUM | LOW>] <plan section/line> — <issue>
   Basis: <requirement broken (SPEC § or criterion, the user's task) or rubric rule by name> — <how this plan breaks it>
   Change: <concrete plan edit>

Every HIGH or MEDIUM issue needs a `Basis:` naming the requirement it breaks (SPEC section or acceptance criterion, plan step, the user's task) or the rubric rule it violates (by name), and how. A HIGH or MEDIUM without one is read as LOW.

DESIGN ISSUE (RED only):
<root cause + suggested rework>

ASSUMPTIONS REVIEWED:
1. <assumption> — ✓ sound | ✗ flagged: <reason> | ⚠ caveat: <note>

TRADEOFFS REVIEWED:
1. <tradeoff> — ✓ correct framing | ⚠ alternative missed: <suggestion>

OPEN QUESTIONS ADDRESSED:
A. <question> — <answer, or "needs operator judgment: <reason>">

RISKS NOT IN PLAN:
- <risk> — Mitigation: <suggestion>

Priority: HIGH blocks execution · MEDIUM should be revised, and the builder's exit rule decides whether it can wait · LOW could defer.
```

## Rubric profiles

Bug review and architecture review have **inverted error-cost asymmetry**. A missed bug is a point failure — it resurfaces via tests, production, or a later review. A missed architectural decision is a *rate* failure that compounds across every future change. One rubric can't serve both: a precision-tuned exclusion list ("don't flag style without measurable impact") is right for diffs and silently gags architecture review, because most structural violations have no failing test and read as "style".

| Pass | Scope | Append | Tuning |
|---|---|---|---|
| **Correctness** | the diff | rules file + **Profile A** | Precision — suppress noise |
| **Architecture** | the FULL touched modules (structure is invisible in a 20-line hunk) | rules file + **Profile B** | Recall — false positives are cheap, misses compound |

### Profile A — Correctness (precision)

```markdown
## Rubric — Correctness pass

Apply the prepended rule set to the diff. Flag violations; do NOT flag what the EXCLUSIONS rule out.

### EXCLUSIONS (do NOT flag)
- Theoretical risks requiring unlikely preconditions
- Defense-in-depth when the primary defense is adequate
- Style preferences without measurable impact
- Code in files outside the diff scope, unless the diff broke it (such as a caller of a changed function)
```

### Profile B — Architecture (recall)

```markdown
## Rubric — Architecture pass

Work the prepended rule set as an EXPLICIT CHECKLIST over the full touched modules (read each touched module in full, not just the changed lines). For EACH rule, cite every violation with `file:line`, or write "none found". Enumerate rule by rule — silence on a rule is not allowed. A whole rule category that cannot apply to this code may be closed with one line and a reason (e.g. "Concurrency: N/A — single-threaded synchronous CLI, no event loop"); everything else is listed rule by rule.

### INVERTED EXCLUSIONS (recall over precision)
- Flag every structural violation **even if no test fails and nothing is currently broken**. Latent structural debt is the target.
- Do NOT suppress as "style preference without measurable impact" — for architecture, structure IS the measurable impact.
- A false positive costs a human seconds; a false negative compounds across every future change. When unsure, flag it.
- In scope: every module the diff touches, read in full. Out-of-diff modules are in scope when a touched module's structure implicates them.
- Sort by cause: violations the change introduced or made worse go under ISSUES; violations that were already there go under PRE-EXISTING. Still report both.
```

## Invocation

Run from the project root. Codex inherits the working directory and loads the project's `AGENTS.md`.

**Sandbox — pick by environment, every time:**

```bash
# Bypass ONLY inside a container, where the container is the real sandbox. On the host, Codex's own
# read-only sandbox. One `=`-joined token so zsh's no-word-split can't mangle it.
if [ -f /.dockerenv ]; then CODEX_SANDBOX=--dangerously-bypass-approvals-and-sandbox; else CODEX_SANDBOX=--sandbox=read-only; fi
```

On the host, read-only means Codex can read files and run read-only commands (`git`, `rg`, linters with caching off, small probes) but **cannot write** — so tests that create files, and anything taking a build-tool lock, fail for it. The builder runs every gate itself and states the results in "Final state"; Codex marks those `⚠ trusting reporter's claim`, which is correct, not a gap to chase.

Write each assembled prompt to a file and pass it on stdin (`-` as the prompt argument): a prompt in argv hits the argument-length limit on large reviews, breaks on shell quoting, and shows in every process list. Capture the reviewer's final message with `-o`. **Parse the verdict from the `-o` file, never from stdout** — stdout echoes the prompt, so its first `VERDICT:` line is the template's placeholder. Keep the prompt and verdict files outside the repo — `TMP=$(mktemp -d)` once per phase — so they never get committed.

**Code review** (one run per pass; the two passes are independent and can run in parallel):

```bash
codex "$CODEX_SANDBOX" -c model_reasoning_effort=high exec -o "$TMP/arch-r1.verdict" - < "$TMP/arch-r1.prompt.md" > "$TMP/arch-r1.log" 2>&1
```

**Plan review** — add `--skip-git-repo-check`, since plans can live outside a git repo, where `codex exec` refuses to start:

```bash
codex "$CODEX_SANDBOX" -c model_reasoning_effort=high exec --skip-git-repo-check -o "$TMP/plan-r1.verdict" - < "$TMP/plan-r1.prompt.md" > "$TMP/plan-r1.log" 2>&1
```


**Dead runs.** A run is dead when Codex exits non-zero, the `-o` file is missing or empty, it has no parseable `VERDICT:` line, or the log lacks Codex's `tokens used` completion line. A dead run is not a verdict — never read it as "no findings" — and it does not count as a round. Keep its prompt and log, and rerun it once **over the same required scope**: cut only incidental reading (name the exact files to read; forbid dumping data, lockfiles or generated output), or split the scope into partitions that together cover all of it, where the pass clears only when every partition returns a verdict. If the rerun dies too, or any partition stays dead, stop and show the user the log tail; the gate stays blocked.

**Model and effort.** The model comes from `~/.codex/config.toml`; pass `-m <model>` only when overriding. Reasoning effort is pinned to `high` on every call rather than inherited: higher settings burn the usage quota fast for a gate that runs every phase, and a fixed effort keeps verdicts comparable across runs. A review reads the diff *plus* every file it spot-checks, so a small-context model aborts mid-run on large phases (`remote compaction failed`, stream disconnect). For anything past a few thousand lines, use the largest-context model your account has, and **chunk standing-code review to ≤~4K LOC per run** — one run per subsystem, then synthesise the verdicts yourself. A run that dies mid-way is almost always context pressure: check model and chunk size before blaming anything else. Check `codex --version` and update the CLI before blaming a model error.

**Authentication.** Codex uses its own auth (`codex login`). On an auth error, surface the exact error text to the user and stop.

## Iteration loop

Every plan review and code review loops until the **exit rule** says continue, or pauses for the user. Code review returns two verdicts; the exit rule reads both passes together.

**Count the open findings** after each round, from each pass's latest verdict:

- **Red** — a HIGH finding with a `Basis:`, or the problem in the `SUMMARY:` of a pass whose verdict is RED, whether or not it cites a `Basis:`. When they are the same problem, that is one red.
- **Yellow** — a MEDIUM finding with a `Basis:`.
- **Not counted** — pre-existing problems (below), LOW findings, HIGH or MEDIUM findings without a `Basis:` (read as LOW), and findings the user has dismissed or accepted as they are. A finding the user wants fixed still counts.

Add the two passes together. Count problems, not mentions: one raised twice, in one pass or across both, counts once at its highest severity. A finding you push back on stays counted until the reviewer drops it, the user dismisses or accepts it, or you prove it pre-existing (below).

**Pre-existing problems.** In a code review, a problem belongs to the change when the change introduced it or made it worse, wherever the cited line sits. Anything else was there before: the reviewer lists it under `PRE-EXISTING`, and it never counts, whatever its severity. List these in the plan file's `## Reviews` for the user and fix one only when the user asks. The base is fixed when the review starts and never moves, even when fixes are committed; a root commit has none, so nothing in it is pre-existing. Later rounds review the original scope plus the review fixes, committed or not, and nothing else. Check the reviewer's sorting against that base. Move an item from `ISSUES` to pre-existing only when you can show the same problem, no smaller, at the base, and record that proof beside it. A `PRE-EXISTING` item the change did cause counts at its severity.

**Exit rule.** The plan review and the phase review each count their own rounds. Every re-review is one round, whether it runs both passes or only one; a pass that didn't run keeps its latest findings in the count.

| After round | Continue as soon as open findings are | Otherwise |
|---|---|---|
| 1–2 | no red, no yellow | fix every red and yellow, re-review |
| 3–5 | no red | fix every red, re-review |
| 6 | no red | **pause and notify** |

From round 3, fix reds only and leave the yellows listed: every extra fix gives the next round more to read and more to break.

**Same red, three fix attempts:** when a problem still counts as red after a third attempt to fix it, **pause and notify** at that round, whatever the table says. It is the same red when the underlying problem is the same, even if the wording or line has changed. Its attempts keep counting through rounds where it is absent or downgraded, but only a round where it is red pauses. A push-back is not a fix attempt. A red that survives three usually means the design is wrong, not the code.

**Pause and notify:** stop looping. Record in the plan file's `## Log` that the review is paused, the round, each open finding, what was tried, and the decision needed, and commit it — a pause gets its own commit. Then tell the user the same, through a notification tool if the session has one, and end the turn. With no plan file, tell the user only.

**After a pause:** stay paused until the user has decided what caused it:

- a repeated red: every red that used up its three attempts is dismissed, accepted or sent back to be fixed;
- round 6 or later: every open red is dismissed, accepted or sent back to be fixed.

A partial answer or a bare "continue" leaves it paused: record what was decided in the `## Log` and ask about the rest. Once decided, make every fix the user asked for, plus any the paused round's own row still requires, and re-review. If neither calls for a fix, continue. In a phase review, build-loop step 7 puts a durable ruling in SPEC and re-runs both passes even when nothing else changes; commit it with the fixes so one re-review covers both.

Round numbers carry on, and a red that used up its three attempts and is sent back to be fixed starts again at zero. Every other red keeps its attempts so far. After round 6 every further round uses the round-6 row, so a round that doesn't clear it pauses again even if a red has attempts left.

Working a round:

1. Parse each pass's VERDICT line from its `-o` file. A dead run (see Invocation) has no verdict: rerun it first.
2. Read each HIGH/MEDIUM issue's `Basis:`. A basis is still a claim: check that the cited requirement or rule covers the finding, and check the `file:line`. When either is wrong, push back.
3. Count, then apply the exit rule. Record the counts in the plan file's `## Reviews`, with every open finding: the pass that raised it, severity, `file:line` and the issue. Keep the fix attempts for every red in the list, even one that is absent or downgraded this round. A fresh session must be able to carry on from the plan file alone.
4. **To continue with yellows open:** list each one, with its `file:line`, in `## Reviews`, and report it to the user when the phase lands. Leave what was reviewed as it is: a change after the last review is a new round. Entries in the plan's `## Reviews`, `## Log`, status and ticks are not such a change, nor are the plan-prose fixes build-loop allows at landing, unless they answer an open finding.
5. **To fix:** valid finding → fix it, reds first. A different fix from the one suggested is fine; the re-review grades it. Not a problem at all → push back with reasoning, and list the issue and your counter-position for the user. Never silently skip. A push-back needs a re-review only when the exit rule says fix; when it says continue, the disputed yellow is left open and listed like any other.
6. **LOW issues never block**: fix them in round 1 or 2 when other fixes are being re-reviewed anyway, or leave them and list them when the phase lands.
7. **Architecture findings don't need a failing test to count.** "Nothing is broken yet" is not a push-back; give a substantive structural counter-argument.
8. **After fixes you MUST re-invoke.** A fix that changes code or contract (SPEC decisions, criteria, failure modes) re-runs **both** passes — the other pass has to grade the new state even if it was GREEN. When the round has only push-backs and fixes confined to ARCHITECTURE.md or plan prose, re-run every pass that raised one of those findings; the other keeps its latest findings. The re-review prompt — plan or code — adds a `## Previous round` section just before the rubric: each prior issue with its disposition (fixed at `file:line`, pushed back with the reason, or left open). Instruct the reviewer to verify each disposition independently, then review fresh — not just check the list.

A finding leaves the count only through a re-review, a user ruling, or proof that the same problem was there at the base. Continuing on "I made the edits, so it's resolved" is a process violation — that self-grade is exactly the drift this gate exists to stop.

## When to invoke

**From the build-loop skill:** plan review at Build Loop step 5 (after the final plan, before any code); phase review at step 7 (`--base <phase-start-sha>`, before claiming the phase landed).

**On request:** architecture decisions where a second opinion matters; before merging a feature branch; sanity-checking someone else's code.

**Skip** (discretionary reviews only — the build-loop skill's mandatory gates take precedence: step 5 skips only on its five stated conditions, step 7 never): mechanical refactors (rename, extract, format); test-only or doc-only changes; typo and comment fixes; plans under ~50 lines unless foundational.

---

Plan review BEFORE execution; code review AFTER. Structured prompts — load-bearing claims + concerns + bundled rubric. Two passes for code. Re-invoke after fixes. Exit rule decides; round 6 clears or pauses. VERDICT first.
