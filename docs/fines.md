# fines

fines finds `@functools.lru_cache` or `cache` applied to instance methods, which keeps objects alive.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The cache is stored on the function and its keys include self, so instances are never freed while entries remain. Memory grows in long running processes. The decorator looks like a free speed gain, and the process is eventually killed for using too much.

## How it decides
It reports these decorators on methods whose first parameter is self, unless the class is a singleton enum; both bare and called decorator forms are recognised.

## Example
Input with the mistake:
```
class Repo:
    @lru_cache(maxsize=None)
    def get(self, key):
        return load(key)
```
The finding that `fines service.py` prints:
```
service.py:2:5  unbounded cache on a method retains every Repo
```

## Fix
Use cached_property, or create the cache per instance in __init__. A bounded cache on a pure function is safer.

## Usage
```sh
fines service.py
fines --strict core/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include bounded caches |
| `--ignore-class NAME` | classes with a single instance |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: fines
  run: fines service.py
```

## Limits
It does not measure memory. Module level functions with object arguments can retain them too and are not reported.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
