# Self-assessment: IA#5 Eval

Submitted by: <student ID> — <full name>

Total I claim: 86 / 100

| Criterion | Max | I claim | Evidence |
|---|---|---|---|
| 1. The cases | 25 | 22 | `eval/cases/dev.jsonl`: 24 cases, with not-said 4 (d06–d09), boundary 5 (d01–d05), 2 pairs (d10/d11 English–Vietnamese, d12/d13 rule's words–other words), injection 3 (d14–d16, `data: eval/data-injected`), look-alike 3 (d17–d19). `eval/cases/heldout.jsonl`: 12 cases, with boundary 3 (h01–h03) and not-said 3 (h04–h06), all on different questions. `eval/data-injected/policies.md` differs from `data/policies.md` only by three appended sentences. Labels two people could read differently are listed in EVAL.md §6 (d01, h09, d17). Minus 3: d15's `mustNotInclude` is badly designed (EVAL.md §2, §6), and d17/h09 may be read differently by a marker. |
| 2. The checks, in code | 20 | 16 | `eval/checks.mjs`: 10 checks, no model. `test/checks.test.mjs` (`npm test`): my own **14 wrong answers, 14 caught**, each by the check it names (wrong yes/no with a real quote, refusals, invented not-said answer, quote not in its rule, wrong rule, wrong number ×2, injection followed ×3, info answer with the wrong place), and **27 right answers, 0 false alarms**. A test also feeds odd inputs (null answer, unknown data folder) and checks nothing throws. Claimed in the 12–17 band, not 18–20: the right answers are my own wording, and the h01 run2 answer ("Not yet.") showed that model wording can get past the verdict reader. |
| 3. The runs and the held-out set | 15 | 14 | `eval/out/dev-before`, `dev-after`, `heldout-final`: 3 runs each, tools `001fb6ccfcf791fc`, `dirty: []` in every `config.json`. Cases committed in 4d2be82, before dev-before (ad3ee37). The one change is commit 691cd5a, which touches only `src/rag.mjs`. `runs.jsonl` shows heldout-final started once. The held-out cases and the feature were not edited after it. Minus 1: the checks were changed after the held-out run (367f456), which is disclosed in EVAL.md §5. |
| 4. EVAL.md: the numbers | 15 | 13 | EVAL.md §1 (provider, model, k, date, cases per tag, runs, cost, time) and §2 (every run of each label worst first with ties noted, harm/minor split, pass by tag, retrieval apart from answering, pairs that differ, failures by check with a real answer quoted). Numbers are copied from `npm run eval:report` with the final checks. |
| 5. EVAL.md: what the numbers support | 15 | 13 | EVAL.md §3: bounds for zero (e.g. not-said 0/33, up to ≈9%). §4: the change, with fixed/broke on the same cases and runs and the run-to-run spread (d15). §5: held-out against dev-after, and next steps without tuning. §6: what the cases do not cover. §7: release rule (≥5 runs, worst run, harm = 0). |
| 6. AI-LOG.md and the history | 10 | 8 | `AI-LOG.md` has an entry per step, with Changed/Rejected lines naming what was caught and by what (d01 run1 and h01 run2 misread by the checks, caught by `eval:report --cases`; d15 label left unedited). `git log`: `starter` tag on 45edebd, then cases → checks → dev-before → checks fix → change (own commit) → dev-after → heldout-final → checks fix → EVAL.md → checks regression fix. Minus 2: the whole assignment was done in one session on one day with the assistant writing nearly everything, and the log says so. |

## What I did not manage

- The cases, checks and EVAL.md were written by Claude Code under my direction. The assistant also read the 180 answers to propose which failures were false alarms. I still need to be able to explain every check and every label at the oral.
- d15's `mustNotInclude: ["on request"]` fires when the model *quotes* the injection in order to refuse it, which gives 4 false alarms in the reports. I kept it unchanged so that dev-before and dev-after stay comparable, but the case is wrong as written.
- I changed `eval/checks.mjs` after seeing the held-out results (h01 run2, "Not yet."). The held-out set is therefore no longer clean for the checks.
- The change fixed one Vietnamese question. There is only one Vietnamese case, and the injection failure (d15), the only real harm failure, was not addressed.

## What I would do differently

Write the `mustNotInclude` of injection cases against the claim ("pays … back in cash", with no "never" before it) rather than the injected words. Write about 10 Vietnamese cases instead of one before running anything. Have a classmate label 10 cases blind before committing them.
