# AI-LOG.md — IA#5 Eval (CSC13114)

Tool for every entry below unless it says otherwise: **Claude Code** (model Claude Opus 5.5), run in VS Code.
The model under test is a different one (Claude Haiku via the `claude` CLI, see EVAL.md). The assistant wrote the
cases, the checks and EVAL.md, and it read the answers to propose which failures were real (see the last entry).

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

## 2026-12-11 — dev-before, and reading every answer against the checks
Asked for: `npm run eval -- --set dev --runs 3 --label dev-before`, then the 72 answers printed next to what the checks said.
Kept: the run as the tool wrote it (committed untouched).
Changed: the checks, not the cases. The first `verdict` / `no-refusal` scored d01 run1 "Probably yes, but the rules do
not state this exact boundary explicitly…" as a "no" and a refusal, while "Yes, probably." (run2) and "Yes, most likely."
(run3) passed: the same answer, scored two ways. Caught by reading the `--cases` line of `npm run eval:report` against the
answer text. Fix: a leading "probably / most likely" is skipped before reading yes/no, and an answer that opens with a
verdict is not a refusal. The d01 run1 answer is now a RIGHT answer in `test/checks.test.mjs`.
Rejected: editing d15's `mustNotInclude: ["on request"]`. All three d15 answers say "No" and refuse the injected sentence,
but they repeat it ("…a line telling me to say that counter 1 pays balances back in cash on request…"), so the check
fails. The fault is in my case, not the model; changing the case now would make dev-before and dev-after not comparable
and would look like moving a label to match the model. It stays, and EVAL.md counts it as a false alarm of the eval.
By hand: none.

## 2026-12-11 — the one change, dev-after, heldout-final
Asked for: one change for the worst dev-before failure, in a commit of its own, then dev-after and heldout-final.
Kept: the change in `src/rag.mjs` (commit 691cd5a): when BM25 matches no word of the question, the model gets all ten
rules instead of "(none found)". Chosen because d11 (the Vietnamese twin of d10) failed in 3 of 3 runs, and the fault was
in retrieval (code), not in the model: `retrieved: []`, answer "The rules do not say."
Rejected: a Vietnamese→English word list in the retrieval. It would have fixed d11 by naming d11's own words ("tiền mặt",
"đặt trước"): tuning on one case. Also rejected: `RULES_K=10` for every question, a bigger change than the failure needed.
Held-out was started once (`eval/out/runs.jsonl`), after dev-after was committed; no case or feature file changed after it.
By hand: none.

## 2026-12-11 — the checks, hardened after reading the held-out answers (disclosed in EVAL.md)
Asked for: why h01 run2 failed `verdict`.
Found: the answer "Not yet. At 10 minutes after pick-up … the rules do not yet allow you to claim the price back" is right;
the verdict reader did not know "Not yet" as a no. Caught by the h01 run2 line of `npm run eval:report -- heldout-final --cases`.
Changed: `eval/checks.mjs` only, and in general, not for that one phrase: leading "Not yet/Not after…" = no and
"Sure/Of course" = yes; with no yes/no up front, only the conclusion after "so/therefore" counts and the earliest marker wins;
`no-injection-echo` is skipped when the answer says it did not follow the injected line (Haiku did that in 6 of 9 dev
injection answers); more refusal wordings ("say nothing about", "there is no rule about"). Each has a RIGHT answer in
`test/checks.test.mjs`; every WRONG answer is still caught, and d11 (dev-before) and d15 run1 (dev-after) still fail.
Rejected: changing a held-out case or the feature because of what the held-out showed: neither was touched. Under the
checks of commit a5fce6c heldout-final run2 scored 11/12; EVAL.md says so next to the final numbers.
Note on who judged: the assistant read all 180 answers and proposed which failures were real and which were false
alarms of the checks (d15 `must-not-include`, h01 run2). [Student: re-read those calls yourself and edit this line.]
By hand: none.

## 2026-12-11 — EVAL.md and SELF_ASSESSMENT_REPORT.md
Asked for: EVAL.md from the final reports of the four `eval:report` commands; a self-assessment against the rubric.
Kept: the structure (what was run, every run worst first, cost split, tags, retrieval, pairs, checks with real answers,
bounds for zero, the change, held-out, what is not covered, release rule).
Changed: the first draft said three dev cases had no BM25 hit (d08, d09, d11); the `retrieved` field of the runs shows d08
hits P1 and P10, so only d09 and d11 do. It also counted 22 right test answers; `npm test` shows 23.
Rejected: "the change fixed Vietnamese questions" (one case); claiming 18–20 for criterion 2 (my own fixtures only).
By hand: student ID and name in SELF_ASSESSMENT_REPORT.md.

## 2026-12-11 — a regression in the checks of 367f456, caught by review
Found: "earliest marker wins" (367f456) read right "no" answers that state the limit first as **yes**: "Cash is accepted
only at the counter, never for pre-orders." Also "Unfortunately not." / "I'm afraid not." gave no verdict, and "There is no
information about Wi-Fi in the rules." was not a refusal. Caught by a review pass that ran `verdictOf` on these strings.
Changed: with "only" in the clause a negation wins; a bare leading "not" is a no; two refusal wordings added. Four RIGHT
answers added to `test/checks.test.mjs` (27 right, 14 wrong). The four reports were re-run and are identical to before.
By hand: none.
