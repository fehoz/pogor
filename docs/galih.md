# galih

galih detects test functions or classes redefined with the same name so only the last one runs.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The later definition replaces the earlier one in the module namespace, and the runner never collects the first. Coverage of a case is silently lost. Copy and paste with an unchanged name causes it, and nobody notices because the total count rarely gets compared.

## How it decides
It reports duplicate function names at one scope in test files, ignoring overload and property setters; methods within the same class are compared together.

## Example
Input with the mistake:
```
def test_login():
    assert ok()
def test_login():
    assert other()
```
The finding that `galih tests/` prints:
```
test_user.py:3:1  test_login redefines the test on line 1
```

## Fix
Rename one of the tests to describe its case. Compare the collected test count before and after.

## Usage
```sh
galih tests/
galih --all-files test_user.py
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--all-files` | apply to non-test modules too |
| `--format json` | emit findings as JSON lines |
| `--ignore NAME` | allow a redefinition |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: galih
  run: galih tests/
```

## Limits
Duplicates across files are legitimate and ignored. Parametrised cases with repeated ids are not examined.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
