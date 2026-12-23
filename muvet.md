# muvet

muvet detects `is` or `is not` comparisons with string, number or tuple literals.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Identity depends on interning and compilation details, so the test may succeed in one place and fail for an equal value built at runtime. Recent interpreters emit a SyntaxWarning that is easy to miss in logs. Small integers make it look reliable, leading to branches that are skipped for no obvious reason.

## How it decides
It reports identity operators where either side is a literal other than None, True, False or Ellipsis; chained comparisons are split and judged pair by pair.

## Example
Input with the mistake:
```
if status is "ready":
    start()
```
The finding that `muvet utils.py` prints:
```
utils.py:1:4  identity comparison with a string literal
```

## Fix
Use == or != to compare values. Run the code with warnings turned on to find others.

## Usage
```sh
muvet utils.py
muvet --strict src/**/*.py
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report is True and is False |
| `--fix-preview` | show the equality form |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: muvet
  run: muvet utils.py
```

## Limits
Comparisons of two variables holding strings are not reported. Sentinel objects compared by identity are correct and ignored.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
