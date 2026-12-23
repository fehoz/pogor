# pofas

pofas audits `int(os.environ.get(...))` and similar conversions where `bool()` turns any non-empty string into true.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
bool("False") and bool("0") are both true, so a flag meant to disable a feature enables it. Debug modes reach production this way. The line looks like a proper conversion, so protective settings are turned off by accident.

## How it decides
It reports bool applied to environment or command line strings; defaults supplied to the lookup are examined too.

## Example
Input with the mistake:
```
DEBUG = bool(os.getenv("DEBUG", "False"))
```
The finding that `pofas settings.py` prints:
```
settings.py:1:9  bool of an environment string is true for "False"
```

## Fix
Compare the lowercased value against an explicit set such as "1" and "true". Reject values that are neither true nor false.

## Usage
```sh
pofas settings.py
pofas --strict config/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include values read from configparser get |
| `--fix-preview` | show a membership test |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pofas
  run: pofas settings.py
```

## Limits
Strings passed through helper functions are not traced. argparse type=bool has the same fault and is reported only when literal.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
