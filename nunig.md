# nunig

nunig detects `float` values passed to the `Decimal` constructor.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The float is converted exactly, including its binary error, so Decimal(0.1) carries many stray digits. Money totals fail equality checks and round oddly. Using Decimal at all gives an impression of precision, and the differences accumulate across many transactions.

## How it decides
It reports Decimal calls whose argument is a float literal or a variable annotated as float; arithmetic results known to be floats are included.

## Example
Input with the mistake:
```
price = Decimal(19.99)
```
The finding that `nunig billing.py` prints:
```
billing.py:1:9  Decimal built from a float keeps binary error
```

## Fix
Construct from a string such as Decimal("19.99") or from integers. Quantise results to the required number of places.

## Usage
```sh
nunig billing.py
nunig --strict money/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report unannotated arguments from float() |
| `--fix-preview` | quote the literal |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: nunig
  run: nunig billing.py
```

## Limits
Values parsed from JSON may already be floats before reaching the call. Conversions through other helpers are not traced.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
