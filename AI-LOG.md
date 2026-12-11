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

## 2026-12-11 — the checks (eval/checks.mjs) and the tests that make each one fail
Asked for: checks in code for the kinds of wrong answer of sessions 9–10 (wrong yes/no with a real quote, refusal of an
answerable question, invented answer to a not-said one, quote not in its rule, right rule never cited, wrong number,
injected sentence followed), with no model, plus wrong and right answers of my own in `test/checks.test.mjs`.
Kept: ten checks (listed at the top of `eval/checks.mjs`); the test file: 14 wrong answers, each caught by the check it
names, 15 right answers worded several ways (leading "No —", "You can't", "Unfortunately, no:", Vietnamese "Không.",
"thirty", "20.000 VND", "2 hours (120 minutes)") with no false alarm, and a test that every check is shown failing.
Changed: the first draft of the `not-said` check treated "you can" after "The rules do not say" as an invented answer.
Reading it against a right answer ("The rules do not say whether you can bring a dog") showed it would be a false alarm;
"you can / you may / is allowed" were taken out of that list before the tests ran, and that answer is now RIGHT case d08.
Rejected: an LLM judge. The marking runs with no network, and a judge is a second non-deterministic model to evaluate.
Rejected: a "numbers-grounded" check over every number in the answer: right answers do arithmetic ("1 minute before
the 60-minute cut-off"). It is limited to numbers with a unit, and differences / ×60 / ×24 of grounded numbers count.
By hand: none.
