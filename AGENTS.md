# codex-reviews-claudes-build-loop — public Claude Code plugin: a spec-first build loop, reviewed by Codex
**Phase:** building

## Rules

- This repository is public. Name its owner as `David` / `@holarchic` only.
- Never push without the identity scan below.
- Never push straight to main.
- The skills stay self-contained: no references to files outside this repository.
- Never reintroduce a fallback reviewer. Codex is required by design (SPEC.md, Decisions).
- Skills are prose contracts: after changing one, re-run the end-to-end test. Codex review of skill text alone missed gaps the test runs found.
- Plugin-facing names stay fixed: repo `codex-reviews-claudes-build-loop`, skills `build-loop` and `codex-review`.

## Run and test

Needs Claude Code and Codex CLI ≥0.160, logged in (`codex login status`). There is no runtime code and there are no env vars.

- Validate: `claude plugin validate .`
- Self-contained check, no hits expected: `git grep -n -i -E '/Users/|/home/' -- skills/`
- Identity scan: `git log --all --format='%an <%ae>%n%cn <%ce>' | sort -u`
- End-to-end test: a fresh agent runs `/build-loop plan` then `/build-loop build` on a scratch greenfield repo.

## Where things are

- `skills/`: the `build-loop` and `codex-review` skills, the 40-rule architecture rubric and the doc templates.
- [SPEC.md](SPEC.md): what the plugin must do. [ARCHITECTURE.md](ARCHITECTURE.md): how it is laid out.
- [TASKS.md](TASKS.md): status and open work. [NOTES.md](NOTES.md): dated decisions.
- The eval of this loop: [do-llm-reviews-improve-code](https://github.com/holarchic/do-llm-reviews-improve-code). Its `skills/` is a pinned snapshot of this repo's.
- Plans and other working notes stay out of Git.
