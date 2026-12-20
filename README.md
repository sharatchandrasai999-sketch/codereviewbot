# 🔍 CodeReviewBot: a second pair of eyes on every diff

[![CI](https://github.com/sharatchandrasai999-sketch/codereviewbot/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/codereviewbot/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/codereviewbot) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/codereviewbot/)

**Did this pull request just leak an API key?**

CodeReviewBot reads a unified diff and flags what a reviewer would want to catch: **hardcoded secrets, TODOs, long functions, missing error handling and debug leftovers**. On the sample patch it finds **5 issues in 2 files, including 2 high-severity secrets**, and returns a **REQUEST CHANGES** verdict. No LLM, no API keys, no network, no dependencies.

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/codereviewbot](https://sharatchandrasai999-sketch.github.io/codereviewbot/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/codereviewbot/` |
| ✅ **Tests** | 11 passing in CI on every push |

![CodeReviewBot live demo: 5 findings, verdict REQUEST CHANGES](docs/screenshots/demo.png)

---

## The problem

Reviewers get tired. A `print()` left in, a TODO nobody tracks or an `sk-...` key pasted for a quick test can slip through a long review. These are mechanical checks, so a tool should do them before a human spends attention.

## What it flags (added lines only)

| Check | Severity | Looks for |
|---|---|---|
| **Hardcoded secrets** | high | `api_key = "..."`, `password = "..."`, AWS keys (`AKIA...`), `sk-...` tokens, private key blocks |
| **TODO / FIXME / XXX** | medium | comments left in code |
| **Long functions** | medium | an added `def` followed by more than 40 added lines before the next `def` or end of file |
| **Missing error handling** | medium | an added `open(` or `requests.` call in a hunk with no `try`/`except` in the same hunk |
| **Debug leftovers** | medium | `print(`, `console.log`, `pdb`, `breakpoint(` |

The verdict is `APPROVE` when there are no high-severity findings and `REQUEST CHANGES` when a secret (or any other high-severity finding) is present.

## How it works

```mermaid
flowchart LR
    A[sample.patch<br/>unified diff] --> B[Split into files and hunks]
    B --> C[Keep added lines only]
    C --> D[Run 5 checks]
    D --> E[Findings by file<br/>with line and severity]
    E --> F[Template summary<br/>no LLM]
    E --> G{Any high severity?}
    G -- yes --> H[REQUEST CHANGES]
    G -- no --> I[APPROVE]
```

## Example output

```markdown
# Code Review

## Findings

5 finding(s): debug (1), long-function (1), secret (2), todo (1).

### `src/auth.py`

- Line 4 [high] **secret**: hardcoded api_key
- Line 4 [high] **secret**: API key starting with sk-
- Line 4 [medium] **todo**: TODO comment left in code
- Line 5 [medium] **debug**: print() leftover

### `src/utils.py`

- Line 3 [medium] **long-function**: function 'process_records' has ~51 added lines (over the 40-line heuristic)

## Summary (template, no LLM call)

This diff adds 5 flagged item(s) across 2 file(s), covering: debug, long-function, secret, todo. The file with the most findings is `src/auth.py` — review it first.

## Verdict: REQUEST CHANGES
```

The "Summary" section is a deterministic template that counts findings by type and names the riskiest file. **There is no LLM call anywhere in this project**, and the output says so.

## Project layout

```
codereviewbot/
├── src/codereviewbot/
│   ├── review.py       # diff parser, the 5 checks, summary and verdict
│   ├── cli.py          # `codereviewbot` command
│   └── __main__.py
├── examples/sample.patch
├── tests/test_review.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/codereviewbot.git
cd codereviewbot
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .

codereviewbot examples/sample.patch
git diff main > mychange.patch                # review your own branch
codereviewbot mychange.patch --out review.md
```

Default output goes to stdout; `--out` writes a markdown file. A missing diff file exits with code 2 and a plain error message.

## Tests

```bash
pip install pytest
python -m pytest
```

11 tests cover each check, the clean-diff `APPROVE` path, the secret-forces-`REQUEST CHANGES` rule, the guarded-vs-unguarded `open()` case, `--out` and the missing-file error.

## Limitations and next steps

- The long-function check counts added lines only, so it is a nudge, not a measurement; long functions split across hunks can be missed.
- Regex secret patterns catch common formats, not every possible token.
- Next: run it as a GitHub Action that comments on pull requests, and add an optional LLM summary behind a flag.

## License

MIT, see [LICENSE](LICENSE).
