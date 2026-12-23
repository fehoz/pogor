# lules

lules lints `threading.Thread` targets that update shared counters or containers without a lock.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Updates like count += 1 are several bytecode steps, so concurrent threads lose increments. Totals drift by small amounts under load and never in a quick test. The global interpreter lock is often wrongly assumed to protect them, although it becomes visible once real traffic arrives.

## How it decides
It finds functions used as thread or executor targets and reports augmented assignments to module or instance state outside a with lock block; both global names and attributes of shared objects count.

## Example
Input with the mistake:
```
total = 0
def work():
    global total
    total += 1
```
The finding that `lules metrics.py` prints:
```
metrics.py:4:5  total is updated by threads without a lock
```

## Fix
Guard the update with threading.Lock or collect results through a queue. Keep the locked section as small as possible.

## Usage
```sh
lules metrics.py
lules --strict collectors/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include appends and dictionary writes |
| `--lock-names LIST` | names recognised as locks |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: lules
  run: lules metrics.py
```

## Limits
It cannot prove that only one thread runs the function. Synchronisation by joining between writes is not recognised.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
