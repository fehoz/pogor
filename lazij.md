# lazij

lazij lints `datetime.strptime` or `strftime` format strings that use `%Y` with `%V` or `%G` with `%m`.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
ISO week numbers belong to the ISO year, not the calendar year, so dates around New Year are formatted into the wrong year. Reports are wrong for only a few days annually. All other test dates look right, which makes the defect seem impossible to reproduce.

## How it decides
It inspects literal format strings for mixtures of ISO week directives and calendar directives; format specifications inside f-strings are included.

## Example
Input with the mistake:
```
label = day.strftime("%Y-W%V")
```
The finding that `lazij report.py` prints:
```
report.py:1:22  %V must be paired with %G, not %Y
```

## Fix
Use %G with %V, or use date.isocalendar. Test with the first and last days of several years.

## Usage
```sh
lazij report.py
lazij --strict exports/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report %U and %W with %G |
| `--format json` | emit findings as JSON lines |
| `--fix-preview` | show the corrected format |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: lazij
  run: lazij report.py
```

## Limits
Format strings held in variables from configuration are not read. Locale specific directives are ignored.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
