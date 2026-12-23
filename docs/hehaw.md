# hehaw

hehaw lints `zip()` calls over sequences expected to match in length that omit `strict=True`.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
zip stops at the shortest input and silently drops the rest, so a missing column or label loses data without an error. The result looks well formed. It appears only when upstream data is uneven, so the missing items are noticed only in final totals.

## How it decides
It reports zip calls without the strict keyword where the arguments are parallel names, on projects requiring Python 3.10 or later; calls with a single iterable are ignored.

## Example
Input with the mistake:
```
for name, score in zip(names, scores):
    save(name, score)
```
The finding that `hehaw --target 3.11 etl/` prints:
```
merge.py:1:20  zip may silently drop unmatched items
```

## Fix
Pass strict=True so unequal lengths raise ValueError. Add a test with unequal inputs to confirm the error.

## Usage
```sh
hehaw --target 3.11 etl/
hehaw --strict merge.py
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--target VERSION` | lowest interpreter version |
| `--allow-infinite` | skip zips that include itertools.count |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: hehaw
  run: hehaw --target 3.11 etl/
```

## Limits
Lengths are unknown at analysis time, so intentional truncation is also reported. It does not check zip_longest usage.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
