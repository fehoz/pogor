# ceham

ceham detects `raise` statements inside `except` blocks that drop the original cause without `from`.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The traceback reads as if a second error happened while handling the first, or the context is hidden by a generic message. Debugging production failures takes much longer. The new exception looks informative in review, while the real failure is buried or gone from the log.

## How it decides
It reports raising a new exception inside a handler without from err or from None; bare re-raise statements are always accepted.

## Example
Input with the mistake:
```
try:
    load()
except KeyError:
    raise ConfigError("bad config")
```
The finding that `ceham api.py` prints:
```
api.py:4:5  new exception raised without from clause
```

## Fix
Write raise ... from err to keep the cause, or from None to hide it on purpose.

## Usage
```sh
ceham api.py
ceham --strict services/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require from err rather than from None |
| `--format json` | emit findings as JSON lines |
| `--ignore EXC` | exception types exempt from the rule |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: ceham
  run: ceham api.py
```

## Limits
Re-raising a stored exception object is allowed. It cannot judge which cause would be most useful.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
