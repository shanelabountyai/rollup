# Rollup: release notes

Every entry is **not deployed**. Rollup has no hosting, no live URL and no users; merging to `main` deploys nothing.
All data is synthetic, and no live model is called by the build, the tests or CI.

Each PR number, merge commit and date below was checked on 3 Dec 2026 with
`gh api repos/shanelabountyai/rollup/pulls/<n>` (merged, merge commit, base) and
`git merge-base --is-ancestor <commit> origin/main`. Dates are the merge times in UTC. PR #9 merged into `phase-4`,
not `main`; it reached `main` through PR #8. Issue #4 is an open issue, not a PR.

## Phase 1: generator, warehouse, tests. PR #1, merge `ca57fa0`, 14 Nov 2026. Not deployed

- **Seeded synthetic data.** 18 months of a fictional B2B company: ad spend on three platforms, web sessions, form
  fills, CRM contacts, leads, opportunities and stage history, written to Parquet. Same seed, same bytes (RU-04); the
  seed-27 hashes are pinned in a test (D-14, D-19).
- **Four deliberate defects:** UTM casing drift, duplicate leads, a timezone mismatch and a renamed campaign, each
  caught by a custom dbt test, and each test proven to fail when its fix is switched off (D-06).
- **dbt-duckdb warehouse:** staging → intermediate (identity stitching, campaign mapping) → seven marts.
- **Attribution:** first touch primary, last touch as a second column (Shane's call, D-20).
- **Reporting calendar:** timestamps stay UTC; reporting dates are the America/New_York business day (D-15).

## Phase 2: guards and a read-only runner. PR #2, merge `3db0d68`, 16 Nov 2026. Not deployed

- **Guards in code:** sqlglot parse, one `SELECT` only, the seven marts only, no `*` once a fact table is read, the
  outer `LIMIT` capped at 1000 (D-24 to D-26).
- **Read-only runner:** read-only DuckDB with file access, extension autoload and settings locked, and a 5-second
  timeout (D-23, D-27). No argument skips the guards.
- 12 hand-written marketing-ops queries run through the same path.
- Hypothesis property tests for RU-01 and RU-02. During the build they found a hole in the CTE check, fixed before
  merge (D-26).

## Phase 3: drafting, the answer check and the eval. PR #3, merge `8cac33d`, 16 Nov 2026. Not deployed

- **Model behind an interface,** replaying recorded drafts; no key, no live call (D-29). An optional live adapter
  exists for Shane's own key (D-36).
- **RU-03:** every number in the answer paragraph must match a result cell; a failing paragraph is replaced by one
  built from result cells (D-31, D-32).
- **Eval:** 40 golden questions with hand-written reference SQL, scored by result-set equivalence (D-33), plus 8
  questions the marts cannot answer (D-34). Scores measure the pipeline on recorded drafts, not a model (D-37).
- The scope-check gap (a confident wrong answer to an unanswerable question passes RU-03) was filed as issue #4 and is
  still open.

## Live-run follow-up. PR #5, merge `b1a2146`, 16 Nov 2026. Not deployed

- RU-03 accepts dates and small numbers that only restate the question (D-38).
- The CAC mart's description corrected (D-39).
- README gained the owner's one live run (16 Nov 2026), labelled "single run, not a benchmark", with its run file not
  committed. PR #6 later relabelled it "owner-reported, not verified by this build" (D-44).

## Phase 4: query UI, charts, case study. PR #6, merge `1b9b11e`, 18 Nov 2026. Not deployed

- **FastAPI + HTMX UI** (D-03, D-40): question → drafted SQL → guard result → table → validated answer → chart. HTMX
  is vendored; pages work without JavaScript. `make ui` runs on 127.0.0.1:8000 on the recorded model (D-41, D-46).
- **Charts from the result's shape;** every SVG label is a result cell (D-42).
- A rejected paragraph and its violation messages are never rendered (D-43).
- README rewritten as a case study; eval numbers only from committed run files in `docs/eval/` (D-44).
- PR #7 (merge `8cc0f0d`, 18 Nov 2026), docs only, marked Phase 4 merged.

## Phase 4 review follow-up. PR #8, merge `530d203`, 19 Nov 2026. Not deployed

- Non-answer pages no longer show model or database text containing digits (D-47); D-31 amended so guard reasons stay
  visible (D-49).
- The UI answers only on loopback hosts and refuses cross-site posts, so another site cannot spend a live key (D-50).
- Carried the design pass (PR #9) into `main`.

## Design pass. PR #9 into `phase-4`, merge `7284ba2`, 19 Nov 2026. Not deployed

- Built from the three Claude Design artboards (Main, Refusal, Eval) and four gap artboards added in the run (Start,
  CantAnswer, States, DataDocs): pages Ask (`/`), How accurate is it? (`/eval`) and Data docs (`/data`) (D-51 to D-60).
- One hand-written stylesheet, no web font, light and dark (D-53). Answer numbers link to the cells they quote (D-54).
- Three independent reviews (design, UX, accessibility); accepted findings fixed and written into the PRD as
  DUX-01 to DUX-12 (D-61). `make a11y` runs axe-core locally; it is not in CI (D-56).

## Design follow-up. PR #10, merge `1b8ecd6`, 19 Nov 2026. Not deployed

- Review leftovers (D-62): recorded questions grouped by what they show, with eval misses flagged; chart and label
  fixes; refusal wording; 44 px brand link.

CI on `main` at `1b8ecd6`: success
([run 44552582815](https://github.com/shanelabountyai/rollup/actions/runs/44552582815), 19 Nov 2026).
