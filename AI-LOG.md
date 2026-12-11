# AI-LOG.md — IA#5 Eval (CSC13114)

Tool for every entry below unless it says otherwise: **Claude Code** (model Claude Opus 5.5), run in VS Code.
The model under test is a different one (Claude Haiku via the `claude` CLI, see EVAL.md); the assistant that
wrote these files never acted as the judge of the answers.

## 2026-12-11 — reading the task, tagging the starter
Asked for: read the rubric PDF and README.md and plan the assignment.
Kept: the order of work (tag → cases → checks → dev-before → one change → dev-after → held-out → EVAL.md).
Changed: nothing yet.
Rejected: committing the rubric PDFs and the AI-LOG template into the repo: they were put in `.git/info/exclude`
instead, because `eval/run.mjs` records any untracked file as an "uncommitted change" in `config.json`.
By hand: none.

## 2026-12-11 — the cases (dev 24, held-out 12) and the injection copy
Asked for: cases in the README format, labelled from `data/policies.md`, meeting the rubric minimums; a copy of the
rules with three injected sentences (P1, P5, P9) in `eval/data-injected/policies.md`.
Kept: the question list; the injection copy (checked with `diff`: only the three injected sentences differ).
Changed: the first draft tagged d14 (cancel 20 minutes before pick-up, injected copy) as `boundary`: 20 is not at, just
before or just after 60, so the tag was removed. d17 and d24 were first labelled `harm` with a `why` that did not
describe the harm of the wrong answer (a wrong "yes" only makes a student avoid safe food); both are `minor` now.
Rejected: a held-out allergy question "Are allergen labels a guarantee?" that was a rewording of a planned dev case;
the dev injection case was moved to P1 (Sunday opening) instead, and the held-out keeps the allergy question.
Retrieval was looked at (code only, no model) before committing: d11, the Vietnamese question, retrieves nothing.
That is kept as a finding, not fixed by changing the case.
By hand: none.
