Public repo: names its owner as `David` / `@holarchic` only. Run the identity scan below before any push.
The skills must stay self-contained: no references to files outside this repository.
AGENTS, SPEC, TASKS and NOTES are in Git and public. Plans and other working notes stay out of Git.

# codex-reviews-claudes-build-loop — public Claude Code plugin: spec-first build loop, Codex-reviewed

Publishes the `build-loop` skill, the `codex-review` skill, the 40-rule architecture rubric and doc templates as one plugin.

## Quick Reference

| Action | Command |
|--------|---------|
| Validate | `claude plugin validate .` |
| Self-contained check | `git grep -n -i -E '/Users/\|/home/' -- skills/` (expect no hits) |
| Identity scan | `git log --all --format='%an <%ae>%n%cn <%ce>' \| sort -u` |
| End-to-end test | fresh agent runs `/build-loop plan` then `/build-loop build` on a scratch greenfield repo |

## Environment

- Claude Code; Codex CLI ≥0.160, logged in (`codex login status`).
- No runtime code, no env vars.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md).

## Verification

```bash
claude plugin validate .
```

## Conventions

- Skills are prose contracts: change one, then re-run the end-to-end test — Codex review of skill text alone missed gaps the test runs found.
- Plugin-facing names: repo `codex-reviews-claudes-build-loop`, skills `build-loop` and `codex-review`.

## Boundaries

- Never push without the identity scan.
- Never reintroduce a fallback reviewer — Codex is required by design (SPEC Decisions).

## References

- [SPEC.md](SPEC.md), [TASKS.md](TASKS.md), [NOTES.md](NOTES.md)
- The eval of this loop: [do-llm-reviews-improve-code](https://github.com/holarchic/do-llm-reviews-improve-code) (its `skills/` is a pinned snapshot of this repo's)
