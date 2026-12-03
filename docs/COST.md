# Rollup: cost

**Rollup is not deployed.** No host, database service or model account is set up for it, so it has no running cost
to measure. This file keeps three kinds of figure apart:
- **measured:** a command, a committed file or a GitHub record, with its source;
- **limits:** caps written in the code, which bound usage but are not usage;
- **not measured:** everything else.

It describes `main` at `1b8ecd6` (19 Nov 2026).

## Measured

| What | Figure | Source |
|---|---|---|
| CI for one push to `main` (one job, `ci`: lint, mypy, tests, build, warehouse tests, eval, docs, mutation tests) | 2 min 8 s | GitHub check run on `1b8ecd6`, 15:14:43 to 15:16:51 UTC, 19 Nov 2026; conclusion success |
| Query time for the 34 recorded questions whose query ran (DuckDB execution only, not drafting; the other 14 were refused, errored or had no draft) | 63.5 ms in total; slowest question 3.6 ms | sum of `elapsed_ms` in `docs/eval/recorded-run.json`, produced 18 Nov 2026 on the machine that ran `make eval` |
| `make test` in this run's cloud sandbox | 340 passed in 24.0 s | `make test`, 3 Dec 2026 |
| `make test-warehouse` in this run's cloud sandbox | 144 passed in 13.5 s | `make test-warehouse`, 3 Dec 2026 |
| `make test-mutation` in this run's cloud sandbox | 4 passed in 34.6 s | `make test-mutation`, 3 Dec 2026 |

The sandbox is not CI hardware, and one run is one observation, not a benchmark.

## AI model calls

**None in CI, the tests, `make eval` or the demo.** They use the recorded model, which replays committed drafts and
makes no call (D-29, D-41). A conftest fixture strips `ANTHROPIC_API_KEY` and `ROLLUP_LLM_MODEL` in every test. Model
cost there is zero by construction, not by measurement.

**No token counts are recorded anywhere in the repo.** The run files (`docs/eval/*.json`) carry no token or cost
field, and the owner's one live run (16 Nov 2026, reported in PR #5) has no committed run file. So the cost of a
question on a live model is **not measured**.

## Limits (caps in the code, not usage)

| Limit | Value | Where |
|---|---|---|
| Model calls per question, live model | at most 2 in Rollup's code: one to draft the SQL, one to write the paragraph (the second only when the draft passed the guards and the query ran). The Anthropic client is built with its library defaults, so any retries it makes on a failed request are not bounded here; **not checked** | `rollup/ask.py` (`draft_sql`, `write_answer`) |
| Output tokens per live model call | 1,024 (`max_tokens` default) | `AnthropicModel` in `rollup/llm.py` |
| Live model use | only on explicit opt-in (`make ui MODEL=live` or `--model live`) with a key and a model id set; no default model id | D-36, D-41 |
| Question length | 500 characters | `MAX_QUESTION_CHARS` in `rollup/ui/app.py` |
| Rows returned per query | 1,000 (the outer `LIMIT` is rewritten) | `DEFAULT_MAX_ROWS` in `rollup/guards.py`, D-25 |
| Query time | 5 seconds, then the query is interrupted | `DEFAULT_TIMEOUT_S` in `rollup/runner.py`, D-27 |
| Hosts the UI answers on | loopback by default (`127.0.0.1`, `localhost`, `::1`; a `--host` given on the command line is added), and no cross-site posts, so another site cannot spend a live key | D-50 |

There is **no spend cap, rate limit or monthly budget** on live model calls in the code. The protection is that live
calls happen only when the owner opts in on his own machine (D-41, D-50).

## Not measured

- **Price per question on a live model:** no token counts recorded; no price quoted here.
- **Hosting:** none chosen. D-46 says auth and a pooled connection come before any hosting.
- **Warehouse at a real company's data volume:** the data is one seeded synthetic company, 18 months. Scale and
  concurrency are not tested.
