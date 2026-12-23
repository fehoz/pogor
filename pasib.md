# pasib

pasib checks for dictionaries or sets modified while being iterated over.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Adding or removing entries during iteration raises RuntimeError, and doing the same to a list skips elements without any error. The path runs only when an item matches the removal condition. Test data often has none, so the crash arrives in production long after review.

## How it decides
It reports calls that add or delete on the same collection object named in the enclosing for statement; deleting through del, pop, remove and add are all matched.

## Example
Input with the mistake:
```
for key in cache:
    if expired(key):
        del cache[key]
```
The finding that `pasib cache.py` prints:
```
cache.py:3:9  cache is resized while being iterated
```

## Fix
Iterate over a copy such as list(cache) or build a new collection. Collect the keys first when removals are rare.

## Usage
```sh
pasib cache.py
pasib --strict lib/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report appends to the iterated list |
| `--format json` | emit findings as JSON lines |
| `--ignore-name NAME` | skip a custom container |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: pasib
  run: pasib cache.py
```

## Limits
Modification through another alias or a called function is not seen. Value updates that keep the size are accepted.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
