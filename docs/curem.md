# curem

curem finds `assert` on a non-empty tuple, which is always true.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Writing assert with parentheses around condition and message creates a two element tuple. The check can never fail, in tests or in code. Recent interpreters warn, but the warning is easily lost, which leaves important invariants completely unchecked.

## How it decides
It reports assert statements whose test expression is a non-empty tuple display; empty tuples are excluded because they are always false.

## Example
Input with the mistake:
```
assert (total == 4, "wrong total")
```
The finding that `curem src/` prints:
```
test_math.py:1:8  assert on a tuple always passes
```

## Fix
Remove the parentheses, or wrap only the message onto a new line inside them. Break long assertions inside parentheses around one side only.

## Usage
```sh
curem src/
curem tests/test_math.py
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--fix-preview` | show the corrected statement |
| `--format json` | emit findings as JSON lines |
| `--strict` | also report assert on non-empty string literals |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: curem
  run: curem src/
```

## Limits
Tuples stored in a variable first are not traced. It does not check the logic of the condition.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
