# kozap

kozap audits generator functions whose results are iterated more than once.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
A generator is exhausted after one pass, so the second loop, sum or length calculation sees nothing and returns zero or empty. No exception is raised. The first use in the same function works, which hides the second, which leads to reports that are simply empty.

## How it decides
It tracks names bound to generator expressions or generator calls and reports a later second consumption without reassignment; passing the name to a function that iterates also counts.

## Example
Input with the mistake:
```
rows = (parse(x) for x in lines)
total = len(list(rows))
best = max(rows, default=0)
```
The finding that `kozap stats.py` prints:
```
stats.py:3:12  rows was already consumed on line 2
```

## Fix
Materialise the data once with list() or create a new generator for each pass. Prefer a list when the data fits comfortably in memory.

## Usage
```sh
kozap stats.py
kozap --strict analytics/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include file objects read twice |
| `--format json` | emit findings as JSON lines |
| `--depth N` | follow helper functions N levels |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: kozap
  run: kozap stats.py
```

## Limits
Consumption hidden in other modules is not tracked. Conditional paths may cause false reports.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
