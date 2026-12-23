# ravor

ravor checks `multiprocessing` scripts that start processes without an `if __name__ == "__main__"` guard.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
With the spawn start method, used on Windows and macOS by default, each child imports the main module and would start processes again. The run fails with a bootstrapping error. Linux developers using fork never see it, so the script reaches users who cannot start it at all.

## How it decides
It reports Process, Pool and ProcessPoolExecutor creation at module level outside the main guard; context objects created with get_context are inspected too.

## Example
Input with the mistake:
```
from multiprocessing import Pool
pool = Pool(4)
print(pool.map(abs, [-1]))
```
The finding that `ravor tools/run.py` prints:
```
run.py:2:8  Pool created at import time without a main guard
```

## Fix
Move process creation into a function called under the main guard. Test with the spawn method on your own machine.

## Usage
```sh
ravor tools/run.py
ravor --strict scripts/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report module level side effects in worker modules |
| `--assume-fork` | silence for Linux only projects |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: ravor
  run: ravor tools/run.py
```

## Limits
Creation inside functions called at import time is followed only one level. Frozen executables have further requirements.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
