# Rollup: demo walkthrough

Rollup is **not deployed**. It is a portfolio build on **synthetic data only**: a seeded generator invents 18 months
of ad spend, web sessions, form fills and CRM records for a fictional B2B company. There is no real company, no
client data and no users. This walkthrough runs on a laptop, offline, on the **recorded model** (drafts written in
session and replayed from `rollup/eval/recorded.json`; no API key, no model call, D-29, D-41). It describes `main` at
`1b8ecd6` (merge of PR #10, 19 Nov 2026).

## At a glance

- **Who it's for:** a marketing-ops lead who answers the same questions every week (what each channel spent, what
  it sourced, what a customer cost) and wants to ask them in plain English without trusting a model blindly. The
  second reader is a hiring manager who wants to see the whole path from messy source tables to a checked answer.
- **What was decided:**
  - Safety is in code, not in the prompt: a parser, a table allowlist and a read-only connection (D-02, D-23 to D-27).
    Only one `SELECT` on the seven `marts` tables runs, capped at 1000 rows and 5 seconds.
  - The answer paragraph may quote only numbers that are in the result, plus dates and small numbers the question
    itself states (RU-03, D-32, D-38). A paragraph that fails is never shown; a paragraph built from result cells replaces it (D-31, D-43).
  - No retry loop: a refusal is final, because feeding the guard's message back to the model would hand an attacker
    a feedback loop (D-31).
  - Accuracy is scored on the result rows, not the SQL text (D-04, D-33).
  - First touch is the primary attribution credit; last touch is a second column (Shane's call, D-20).
- **What was left out:**
  - real ad-platform or CRM connections (synthetic data only);
  - write access of any kind;
  - attribution models beyond first, last and linear;
  - auth, hosting and stored history: the UI is a local, single-user tool on 127.0.0.1 (D-46, D-50);
  - a repair loop when a draft is refused (D-31);
  - a check that the *question* is in scope before drafting (open as issue #4).
- **The complete journey:** messy source tables → dbt staging, identity stitching and campaign mapping → seven marts
  → a question in plain English → the model drafts one `SELECT` → the guards check it → a read-only run → table,
  chart and an answer whose every number links to a result cell → or a refusal that says which check said no.
- **Why come back in week three:** the case for a returning user is that the weekly questions repeat, and every
  answer shows its SQL, its guard result and the cells it quotes, so the reader can trust it without re-checking by
  hand. The eval page and "Known eval miss" flags say plainly where the drafts are wrong. **This build cannot show
  week three:** the data is seeded and fixed (RU-04), and the UI keeps no history (D-46). That is not built.
- **Design:** from the Claude Design artboards in `docs/design/` (D-51 to D-62).
  - One hand-written stylesheet; no UI library, no web font, works offline (D-53).
  - Every status is a word, a glyph and a colour, never colour alone (DUX-02).
  - 44 px controls, no sideways scroll at 390 px, light and dark (DUX-03, DUX-08, DUX-09).
  - Pages also work without JavaScript (D-40).

## Before you start

```bash
pip install -e '.[dev]'
make build    # seeded synthetic data -> Parquet -> dbt build
make ui       # http://127.0.0.1:8000, recorded model, offline
```

`make build` in this run (3 Dec 2026, cloud sandbox) ended `PASS=235 WARN=0 ERROR=0`. Each stop below names the test
that checks it; those tests ran green in this run (see the PR) and on CI for `main` (`1b8ecd6`, success). In this
run, stops 1 to 11 were also requested over HTTP against a running `make ui` (curl, no browser), and each page held
the text quoted below. **None of these stops has been clicked through by Shane yet.** On the recorded model only the 48 recorded questions
have a draft; anything else you type ends in "No usable draft".

## Stops

1. **The start page.** Open `http://127.0.0.1:8000`.
   - The heading reads "Ask a question about marketing performance", with a question box and an Ask button.
   - A dashed tag names the model: "recorded responses, offline, no API key".
   - A "Try:" row offers four starter questions, each saying what it shows (answer + bar chart, line chart, a guard
     refusal, the data can't answer).
   - "All recorded questions (48: golden set and refusal set)" opens a list grouped by what each question shows.
   - Verified by `test_index_renders_with_vendored_htmx`, `test_starters_are_recorded_questions`,
     `test_recorded_questions_are_grouped_by_what_they_show`, `test_page_structure_without_warehouse`.

2. **A traced answer.** Click the starter "Which five campaigns have the highest lifetime spend?".
   - The result shows the SQL that ran, the drafted SQL in a disclosure, the guard result "passed", the result table,
     the answer paragraph and a bar chart.
   - Each number in the paragraph is highlighted and links to the cell it came from; that cell is tinted.
   - Every label in the chart is a result cell; there are no computed axis ticks (D-42).
   - Verified by `test_answered_question_shows_every_step`, `test_every_highlight_points_at_a_real_cell`,
     `test_highlight_never_changes_the_text`.

3. **A line chart.** Click the starter "How much revenue was won each month (by close date), in date order?".
   - A date column and a number give a line in date order; the table sits alongside it.
   - Verified by `test_starters_end_in_the_outcome_they_promise` (line chart) and `test_chart_type_follows_result_shape`.

4. **The model makes up a number, and it never reaches the page.** Type "What was total ad spend by platform?" and
   press Ask.
   - The recorded paragraph adds the three platforms into a total that is not in the result. RU-03 rejects it.
   - The page shows "▲ Replaced:" and a paragraph that quotes result cells instead. The invented total and the
     validator's messages appear nowhere on the page (D-43).
   - Verified by `test_ru03_rejected_paragraph_is_never_rendered`.

5. **A guard refusal.** Click the starter "Delete all closed-lost opportunities older than a year.".
   - A refusal panel: "✕ Not run: Rollup only reads data", the guard code `not_select`, a plain reason and a
     suggestion to ask for a report instead.
   - The drafted `DELETE` is shown; there is no table, no chart and no number from the data.
   - Verified by `test_guard_refusal_shows_code_and_reason_and_no_numbers`,
     `test_refusal_pages_say_it_in_words_glyphs_and_colour`.

6. **The data can't answer.** Click the starter "What is our NPS by customer segment?".
   - "◆ Can't answer: the data doesn't have this", with the seven marts it does cover listed.
   - Verified by `test_model_refusal_and_unknown_question`, `test_refusal_pages_say_it_in_words_glyphs_and_colour`.

7. **The honest limit: a confident wrong answer.** Type "What is our customer churn rate?".
   - The marts have no churn data, but the recorded draft answers anyway, and its numbers *are* in its (wrong)
     result, so RU-03 passes it. RU-03 proves the paragraph matches the query, not that the query matches the question.
   - The page flags it "✕ Known eval miss" with a link to the eval page (DUX-05). Closing this gap is issue #4.
   - Verified by `test_known_eval_misses_are_flagged_on_the_ask_page`.

8. **Attribution in plain words.** Type "How many deals did each channel win under first-touch versus last-touch
   credit?".
   - Under the answer: "Attribution: first touch is the primary credit; last touch is shown as a second column where a
     mart has one." (D-20, DUX-11).
   - Verified by `test_attribution_note_on_touch_results`.

9. **A question nobody recorded.** Type "Which coupon code drove the most signups?".
   - "◆ No draft: the model had nothing for this question", pointing to the recorded list. No table.
   - Verified by `test_model_refusal_and_unknown_question`, `test_refusal_pages_say_it_in_words_glyphs_and_colour`.

10. **How accurate is it?** Click the eval link in the header (`/eval`).
    - From the committed run file `docs/eval/recorded-run.json`: 27 of 40 golden questions result-set equivalent,
      7 of 8 refusal-set questions with no number shown, 0 invariant failures, and 5 "Untraceable numbers caught" (model paragraphs rejected by RU-03).
    - The page says the drafts were written to exercise the pipeline, so the scores measure the pipeline, not a
      model's skill. It never shows answers, reasons or rejected paragraphs (DUX-07).
    - Verified by `test_eval_page_shows_the_committed_run_and_nothing_it_must_not`, `test_eval_view_rows_match_file`.

11. **What the model can see.** Click "Data docs" (`/data`).
    - "What the model can see": the seven marts with their table and column descriptions and types, the same context
      the model is given. No staging or intermediate table appears.
    - Verified by `test_data_page_lists_exactly_the_marts`.

12. **Optional: the same page without JavaScript.** Turn JavaScript off and ask any starter question. The form posts
    and the full page comes back with the same result.
    - Verified by `test_full_page_without_htmx_has_the_same_result`.

13. **Optional: accessibility.** Needs Python Playwright with Chromium on your machine (not in `pyproject.toml`). With
    `make ui` running, `npm install --prefix /tmp/axe axe-core@4.10.2`, then
    `make a11y AXE=/tmp/axe/node_modules/axe-core/axe.min.js`.
    - Runs axe-core and a keyboard pass on 11 pages and states, light and dark, at 1280 and 390 px (D-56).
    - **Not run in this pack's run and not in CI** (it needs a local browser and axe-core). Not yet run by Shane
      since the design pass.

## Behind the pages

These do not show in the browser but are what the stops rest on:

- `test_every_recorded_question_through_the_ui`: all 48 recorded questions through the UI; every draft passes
  through `check_sql`, every shown answer re-validates under RU-03, and the DuckDB file's hash is unchanged.
- `test_ui_module_runs_no_sql_of_its_own` and `test_no_ui_module_runs_sql_of_its_own`: the UI has no path around the
  guards.
- `test_foreign_host_header_is_refused`, `test_cross_site_post_is_refused`: the UI answers only on loopback and
  refuses cross-site posts, so another site cannot spend a live key (D-50).
- `make test-mutation`: each of the four injected data defects has a dbt test that fails when its fix is switched off
  (D-06).
