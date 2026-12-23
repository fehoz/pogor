# jesan

jesan finds `return`, `break` or `continue` inside `finally` blocks that swallow active exceptions.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The jump discards any exception in flight, including keyboard interrupts, and the caller receives a normal result. Failures vanish without trace. The block looks like ordinary cleanup followed by a result, so a failed commit is reported to the caller as success.

## How it decides
It reports control flow statements within finally clauses that leave the block; nested try statements are each examined on their own.

## Example
Input with the mistake:
```
try:
    commit()
finally:
    return True
```
The finding that `jesan db.py` prints:
```
db.py:4:5  return in finally discards any raised exception
```

## Fix
Move the return after the try statement and keep finally for cleanup only. Use a context manager where it expresses the intent better.

## Usage
```sh
jesan db.py
jesan --strict src/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report raise inside finally that replaces the error |
| `--format json` | emit findings as JSON lines |
| `--quiet` | count findings only |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: jesan
  run: jesan db.py
```

## Limits
Loops entirely inside the finally block may use break safely and are allowed. Exit handlers in context managers are not analysed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
