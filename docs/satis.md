# satis

satis finds `asyncio.create_task` calls whose task object is not stored anywhere.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The event loop keeps only weak references to tasks, so an unreferenced task can be garbage collected before it finishes. Its exception may also go unreported until much later. Fire and forget looks intentional and tidy, and work disappears with nothing written to the logs.

## How it decides
It reports create_task and ensure_future calls used as expression statements outside a task group; calls made on a loop object are treated the same way.

## Example
Input with the mistake:
```
async def handle(evt):
    asyncio.create_task(audit(evt))
```
The finding that `satis worker.py` prints:
```
worker.py:2:5  task is not referenced and may be collected early
```

## Fix
Keep the task in a set and remove it with a done callback, or use a TaskGroup.

## Usage
```sh
satis worker.py
satis --strict src/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require a done callback that logs errors |
| `--format json` | emit findings as JSON lines |
| `--ignore NAME` | skip a wrapper function |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: satis
  run: satis worker.py
```

## Limits
Storing the task in a short lived local variable is reported only in strict mode. It does not check that tasks are awaited.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
