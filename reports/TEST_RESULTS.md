# Test evidence

## Recorded local execution — 2026-11-08

**10 tests passed**, with successful lint, formatting and offline demo commands. The [full execution log](evidence/2026-11-08-local-validation.log) records command output (stdout and stderr), timestamps, environment versions, exit codes and SHA-256 hashes of the generated results. It preserves the warnings emitted during the run.

- **Source:** [`6eeaf02ce49fcec4b6a969b3bd08eb186fd314e3`](https://github.com/aimiaosu-blip/ai-marketing-transformation-/commit/6eeaf02ce49fcec4b6a969b3bd08eb186fd314e3). All 30 tracked files were checked against the GitHub tree's blob hashes before execution. This documentation update does not change the tested application, tests or input data.
- **Time:** 2026-11-08, 22:59:46–22:59:53, Asia/Shanghai (UTC+08:00).
- **Environment:** macOS 15.7.9, Python 3.12.0, Streamlit 1.66.1, pandas 2.3.3, pytest 9.2.0 and Ruff 0.17.3. This run uses `unittest`, matching the CI test command; pytest is installed but was not the runner for this execution.
- **Commands:** `python -m ruff check .`, `python -m ruff format --check .`, `python -m unittest discover -s tests -v`, `python -m portfolio.demo`, and `python -m json.tool results/metrics.json`. Every command returned exit code `0`.

Verbatim excerpts from the log (the full log includes each test name and warnings):

```text
All checks passed!
Exit code: 0
```

```text
16 files already formatted
Exit code: 0
```

```text
Ran 10 tests in 4.907s

OK
Exit code: 0
```

The offline demo regenerated `results/drafts.json`, `results/metrics.json` and `results/overview.svg`. The logged metrics show **590 manual minutes versus 446 assisted minutes**, with 10 approved items in each condition: `(590 - 446) / 590 × 100 = 24.4%` less assumed total effort. This reproduces the synthetic calculation; it does not establish measured productivity or CPA improvement.

The tests exercise domain rules, blocked approvals, required reviewer identity/reason, final-decision immutability, audit tampering, Streamlit startup and resetting factual confirmation after a copy edit. Streamlit's bare-mode warnings and sandbox CPU-cache lookup warnings appear in the log; the suite still completed successfully. `AppTest` is automated UI coverage, not a manual browser or usability study, and the CLI demo does not itself run a full human approval cycle.

This is evidence of a **local offline run**. It does not establish a remote CI pass, live Ollama inference, creative quality, CPA effects, real business savings, a Docker/dev-container build or production readiness. Earlier results below are historical summaries.

## Initial validation — 2026-10-22

Executed locally on 2026-10-22 with Python 3.12, Streamlit 1.66.1, pandas 2.2.3 and pytest 9.1.1.

Command: `python -m pytest -q`

Result: **9 passed, 0 failed**.

Coverage includes domain calculations and edge cases, human-review gate validation, final-decision immutability, audit tamper detection, Streamlit startup and a project-specific UI interaction. Where optional local inference exists, its adapter is tested with a mock; no live-model performance is claimed.

`python -m portfolio.demo` completed successfully and regenerated JSON and SVG outputs. Initial UI tests exposed an entrypoint-path issue; it was corrected to resolve the app path relative to the test file before the passing run.

These are local test results. See the repository Actions tab for independently executed remote CI results; no remote pass is implied by this report.


## Cleanup validation — 2026-11-02

Executed locally with Python 3.12, Streamlit 1.66.1, pandas 2.3.3, pytest 9.2.0 and Ruff 0.17.3:

- `python -m pytest -q`: **10 passed** (25.46 seconds).
- `ruff check .`: passed.
- `ruff format --check .`: passed.
- `python -m portfolio.demo`: regenerated synthetic outputs successfully.

The added UI regression confirms that checking factual support and then editing the draft resets the confirmation. No live Ollama experiment, Docker/dev-container build or production deployment was performed. Remote CI status is separate from these local results.
