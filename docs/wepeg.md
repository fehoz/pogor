# wepeg

wepeg detects `except asyncio.CancelledError` or `BaseException` handlers that suppress task cancellation.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Swallowing the cancellation keeps a task running after its caller gave up, so shutdown hangs and timeouts fail to apply. The handler looks like defensive error handling. The effect appears only during shutdown or timeout, when operators are least prepared to investigate it.

## How it decides
It reports handlers in coroutines that catch cancellation and neither re-raise nor return through a raise path; tuples of exception types are unpacked before matching.

## Example
Input with the mistake:
```
async def run():
    try:
        await loop()
    except BaseException:
        log.warning("x")
```
The finding that `wepeg consumer.py` prints:
```
consumer.py:4:5  cancellation is caught and not re-raised
```

## Fix
Re-raise CancelledError after cleanup, or catch Exception instead. Test cancellation explicitly with a short timeout.

## Usage
```sh
wepeg consumer.py
wepeg --strict jobs/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require an explicit raise in every such handler |
| `--format json` | emit findings as JSON lines |
| `--ignore-func NAME` | skip a supervisor function |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: wepeg
  run: wepeg consumer.py
```

## Limits
A task may legitimately absorb a cancellation it issued itself, which needs a waiver. Cancellation inside libraries is not visible.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
