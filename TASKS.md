## Status — 2026-12-31

Version 0.3.0: shorter review loop, pre-existing problems never block (T-004), full builds run unattended. T-004.3, the locally installed copies, is next. Nothing is blocked.

## Tasks

### T-004 — Architecture pass blocks only on what the phase wrote · P1
for: user · src: you · done: both skills say pre-existing findings are listed, never blocking; version bumped
- [x] .1 codex-review: findings on code the phase didn't write are reported apart and don't block · ~1h
- [x] .2 build-loop step 7: builder triages; pre-existing goes to the user, fixed only on request · ~1h
- [ ] .3 Mirror both edits in the locally installed skills · ~30m
- [x] .4 End-to-end test on a brownfield scratch repo: the pass ends without a user ruling · ~1h

### T-005 — After fixes, re-check the architecture findings instead of re-auditing · P2
for: user · src: you · done: re-review verifies prior architecture findings, no fresh checklist; version bumped
- [ ] .1 Decide the rule: full checklist once per phase, then verify dispositions on re-review · ~30m
- [ ] .2 Rewrite codex-review rule 6 and Profile B to it; build-loop step 7 and the locally installed skills match · ~1h
- [ ] .3 Try it on one real phase before release: the pass ends within two rounds · ~1h
