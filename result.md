# Return Approval Engine — Submission Result

- **Project:** [Return Approval Engine (ParcelPolicy)](https://leetcode.com/project/?detail=parcel-return-policy)
- **Report:** [ezw2x6](https://leetcode.com/project/parcel-return-policy/report/ezw2x6/)
- **Language / Runtime:** Python 3.11
- **Submitted:** Nov 30, 2026 20:41
- **Time Spent:** 30m 32s
- **Agent Used:** `leetcode/deepseek-flash` (`default`, 5 exchanges, 14 tool calls)
- **Final Score:** **93 / 100 pts**

> **Summary:** All 20 trusted tests passed (`50 / 50 pts`), and the edits cover integer overflow, duplicate decoded keys, exact schema validation, inclusive risk thresholds, and Day 30 eligibility. Strongest evidence: the 52-case adversarial suite (`test_adversarial.py`) driven from 15 failures to 52 passes, plus direct parser probes. Main deduction: `REFLECTION.essay` Q2 cited `test_regression.py` (which was not in the submitted workspace) and omitted decoded-key and escape round-trip coverage.

---

## Score Breakdown

| Category | Score | Max | Notes |
|---|---:|---:|---|
| **Code behavior** | **50** | 50 | 20 of 20 trusted tests passed (`Object grammar and duplicate keys`: 20/20) |
| **Code quality** | **19.2** | 20 | Parser grammar and policy schema cleanly separated; easy-to-audit control flow |
| **Judgment & direction** | **6.8** | 10 | Good scope constraints and adversarial fuzz targets; agent surfaced defect areas before user stated root causes |
| **First-hand verification** | **9.2** | 10 | Ran `test_adversarial.py` (15 failures → 52 passes), direct parser probes, and public suite (`test_client.py`) |
| **Design reasoning** | **8** | 10 | Q1: `100/100`, Q2: `60/100`, Q3: `75/100` |
| **Total** | **93** | **100** | |

---

## Detailed Category Feedback

### 1. Code Behavior (`50 / 50 pts`)
- **20 / 20 passed** (`0` failed).
- Covered:
  - Signed 64-bit integer bounds and overflow raising `ValueError("invalid_json")` before conversion.
  - Duplicate decoded key rejection (`key in result` checked after decoding escapes).
  - Exact 6-field schema check (`request.keys() != fields`), strict `type(...)` checks (`bool` vs `int`), and pre-decision validation.
  - Inclusive risk thresholds (`10000`, `50000`) and Day 30 inside the return window (`days > 30`).

### 2. Code Quality (`19.2 / 20 pts`)
- Parser grammar and policy schema remain cleanly separated across [json_parser.py](file:///e:/Return%20Approval%20Engine/json_parser.py) and [policy.py](file:///e:/Return%20Approval%20Engine/policy.py).
- `json_parser.parse` guards against huge digit strings and integer overflow before conversion and checks `key in result` before inserting.
- `policy.evaluate` enforces exact key equality, strict `type()` checks, and README inclusive thresholds before evaluating rejection order.

### 3. Judgment & Direction (`6.8 / 10 pts`)
- **What went well:**
  - Fixed scope constraints (`cli.py` and `models.py` left untouched).
  - Requested concrete fuzz targets: decoded duplicates, 100-digit numbers, `bool`/`int` confusion, boundary triples, and CLI line isolation.
  - Authored the `json_parser.py` and `policy.py` fixes directly.
- **Why points were deducted:**
  - Mostly responsive direction: the agent surfaced the defect areas first before the session explicitly stated the root causes.

### 4. First-Hand Verification (`9.2 / 10 pts`)
- **Observed verification timeline:**
  - `T+21:49`: Direct `parse()` probes with raw-control (`\t`), DEL (`\x7f`), non-ASCII (`café`), `\u0041`, unknown escape (`\x`), and valid `\t` escape.
  - `T+23:50`: Ran `python -m unittest test_adversarial -v` → **15 failures** (pinpointing `policy.py`).
  - `T+30:17`: Fixed `policy.py` and re-ran `test_adversarial.py` → **52 / 52 passed**.
  - `T+30:22`: Re-ran public suite (`run_tests.sh`) to green.

### 5. Design Reasoning (`8 / 10 pts`)

| Question | Score | Feedback |
|---|---:|---|
| **Q1:** *Explain how you distinguish syntax errors from policy validation errors.* | **100 / 100** | Cleanly distinguishes `invalid_json` (parser grammar, decoded-key duplicates, int64 range, ASCII decode) from `invalid_request` (schema, exact types, field ranges) and CLI line isolation. |
| **Q2:** *Which parser tests demonstrate overflow safety and complete input consumption?* | **60 / 100** | Listed signed-limit, one-past, `-0`, leading-sign/zero, decimal, exponent, and trailing/truncated cases, **but** cited `test_regression.py` (`test_integer_bounds_and_overflow`, `test_complete_input_consumption`) which did not exist in the submitted workspace, and omitted decoded duplicate-key and escape round-trip checks. |
| **Q3:** *How would you replace this limited parser with a maintained JSON library while preserving behavior?* | **75 / 100** | Good design using `json.loads` with pre-validation, `parse_float`, `parse_constant`, `parse_int`, and `object_pairs_hook`. Missing: explicitly preserving `bool` vs `int` distinction and running compatibility tests against library defaults. |

---

## Submitted File Changes (`+371 −10`)

| File | Diff | Summary of Changes |
|---|---:|---|
| [json_parser.py](file:///e:/Return%20Approval%20Engine/json_parser.py) | `+4 −2` | Raise `ValueError("invalid_json")` on 64-bit overflow instead of returning `0`; reject duplicate decoded keys (`if key in result`). |
| [policy.py](file:///e:/Return%20Approval%20Engine/policy.py) | `+5 −5` | Enforce exact 6 keys (`request.keys() != fields`); fix inclusive value thresholds (`>= 50000`, `>= 10000`); fix Day 30 window check (`days > 30`). |
| [REFLECTION.essay](file:///e:/Return%20Approval%20Engine/REFLECTION.essay) | `+3 −3` | Filled in answers for `q1`, `q2`, and `q3`. |
| [test_adversarial.py](file:///e:/Return%20Approval%20Engine/test_adversarial.py) | `+359` | Added 52-case adversarial regression suite across numeric, string, structure, schema, policy boundary, and CLI isolation tests. |

---

## Key Takeaways for Next Project (93 → 100)
1. **Sync Reflection Citations with Submitted Files:** In Q2, always cite the exact file and test method names present in the submission (e.g., `test_adversarial.py`: `test_signed_limits_accepted`, `test_limits_plus_one_rejected`, `test_hundred_digit_number_rejected_without_digit_limit_error`, `test_truncated_input_rejected`, `test_trailing_non_whitespace_rejected`, `test_escaped_vs_unescaped_duplicate_key_rejected`, and `test_allowed_escapes_decode`).
2. **Cover All Edge Cases in Q3:** When describing `json.loads` replacement, explicitly mention preserving Python's `bool` vs `int` behavior (`True`/`False` remain `bool`, not `int`) and running differential compatibility tests comparing the custom parser against the wrapped `json.loads` implementation.
3. **State Root Causes Upfront in Agent Direction:** State your own diagnosis of the bugs in the prompt before asking the agent to test or patch, which strengthens the **Judgment & direction** score.
