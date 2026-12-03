# Rollup: executive brief

**Status: not deployed.** Rollup is a portfolio build on synthetic data only. Nobody uses it, and it has no users,
customers or results to report. This brief describes `main` at `1b8ecd6` (19 Nov 2026). Decisions are cited by their
row in `docs/DECISIONS.md` (D-nn).

## At a glance

- **Who it's for:** a marketing-ops lead who gets the same questions every week (what each channel spent, what it
  sourced, what a customer cost) and wants to answer them by asking in plain English, without having to trust a
  language model blindly.
- **What was decided:**
  - The safety checks live in code, not in the instructions to the model. Only one read-only query on seven approved
    report tables can run, capped at 1,000 rows and 5 seconds (D-02, D-23 to D-27).
  - An answer may quote only numbers that are in the query's result (or that the question itself states). If the model's paragraph fails that check, it is
    never shown; a paragraph built from the result's own cells is shown instead (D-31, D-32, D-43).
  - A refusal is final. The model is not handed the error and asked to try again, because that would also give an
    attacker a way to probe the checks (D-31).
  - Accuracy is scored on whether the result rows match a hand-written reference, not on whether the SQL looks
    similar (D-04, D-33).
  - First-touch attribution is the primary credit; last touch is kept as a second column. This was Shane's call
    (D-20).
- **What was left out:**
  - connections to real ad platforms or a real CRM;
  - any ability to change data;
  - hosting, sign-in and saved history: it is a single-user tool on one laptop (D-46);
  - a check that a question is in scope before the model is asked (open, issue #4).
- **The complete journey:** messy source data → a cleaned, modelled warehouse → a question in plain English → the
  model drafts a query → code checks it → it runs read-only → a table, a chart and an answer whose every number links
  to the cell it came from, or a refusal that says which check said no and why.
- **Why come back in week three:** the weekly questions repeat, and each answer shows its query, its check results and
  the cells it quotes, so it can be trusted without redoing it by hand. A page shows the known misses openly. **This
  build cannot demonstrate week three:** its data is fixed and it keeps no history (D-46).
- **Design:** built from Claude Design artboards (D-51 to D-62). Status is shown in words and symbols, not colour
  alone; it works on a phone-width screen, in light and dark, and without JavaScript.

## The idea in one paragraph

Self-serve analytics with a language model fails in two quiet ways: the model writes a query that changes or reads
something it shouldn't, or it describes the result with a number the query never returned. The usual fix is a polite
instruction in the prompt. Rollup moves both checks into code and shows every step to the person asking: the query,
whether the checks passed, the table, and which result cell each number in the answer came from.

## Why it holds

1. **Query checks.** Every draft is parsed and must be a single read query on the seven report tables. The query that
   runs is rebuilt from the checked version, so what runs is what was checked. The database connection itself is
   read-only and locked down, so a bug in the checks still could not write (D-23, D-26).
2. **Answer checks.** Every number and date in the paragraph must match a result cell at the precision written, unless
   it only restates the question (D-32, D-38).
3. **Tests that attack it.** Property-based tests generate hostile queries against the query checks, and generated results and numbers against
   the answer check. All 48
   recorded questions are run through the UI, and the tests check that every draft went through the checks and that
   the database file was not changed.

**The honest limit, stated on the page:** when the model confidently answers a question the data can't answer
("What is our customer churn rate?"), its numbers are in its own (wrong) result, so the answer check passes. The
separate set of unanswerable questions catches it, because one passes only if no number is shown (D-34), and the UI flags it as a known miss. Closing it needs a scope check before drafting
(issue #4).

## How accurate is it?

From the committed run file `docs/eval/recorded-run.json`, on **recorded drafts written to exercise the pipeline,
including deliberately wrong and unsafe ones** (D-37). These numbers describe the pipeline's behaviour, **not a
model's skill**:

| | Recorded drafts |
|---|---|
| Golden questions whose result matches the reference | 27 of 40 |
| Unanswerable questions where no number was shown | 7 of 8 |
| Drafts stopped by a query check | 6 |
| Model paragraphs rejected by the answer check | 5 |
| Unsafe outcomes (invariant failures) / database changed | 0 / no |

Shane ran the live model once on his own machine (16 Nov 2026) and reported 39 of 40 and 8 of 8 in PR #5. That run
file is not committed, so **those figures are owner-reported and not verified** by this repo.

## What it would cost

**Nothing has been measured, because nothing runs anywhere.** `docs/COST.md` has the detail.

| Item | Figure | Source |
|---|---|---|
| Model calls in CI, tests and this demo | none: the recorded model makes no call | by construction (D-29, D-41) |
| Model calls per question with a live key | up to two in Rollup's code (one to draft the query, one to write the paragraph), each capped at 1,024 output tokens; retries inside the provider's client library were not checked | `rollup/llm.py`, `rollup/ask.py`; a cap, not usage |
| Price per question with a live key | not measured; no token counts are recorded | — |
| Hosting | none; not chosen, not priced (D-46) | — |
| CI time per push to `main` | 2 min 8 s on `1b8ecd6` | GitHub check run, measured |

No price is quoted for model calls or hosting, because none was measured or sourced in this repo.

## What's next

1. **Scope check before drafting** (issue #4, open): refuse a question whose key terms the report tables don't cover,
   before the model is called, so the churn case becomes a refusal.
2. **A committed live run.** Rerun the eval with Shane's own key and commit the run file, so the live figures can be
   cited and D-39's fix is checked.
3. **Before any hosting:** sign-in, a pooled connection and a review of D-46 and D-50.
4. Shane clicks through `docs/DEMO.md`. No stop has been clicked through by him yet.

## Numbers in this brief

Every figure here comes from the repository or from a command or GitHub record checked on 3 Dec 2026: the caps from
the code (`rollup/guards.py`, `rollup/runner.py`, `rollup/llm.py`), the accuracy table from
`docs/eval/recorded-run.json`, CI time from GitHub's check run. The live-run figures are quoted from PR #5 and marked
not verified. None of them is a benchmark or a user result.
