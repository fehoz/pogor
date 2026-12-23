# vetec

vetec finds `os.path.join` or `Path` joins whose later component starts with a slash and discards the base.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
An absolute component replaces everything before it, so files are written to the filesystem root or read from the wrong place. User supplied names can use this to escape a directory. The code reads as concatenation, so the mistake can also become a security hole.

## How it decides
It reports join arguments after the first that are literals beginning with a separator or f-strings starting with one; division operator joins on Path objects are covered.

## Example
Input with the mistake:
```
path = os.path.join(BASE, "/uploads", name)
```
The finding that `vetec storage.py` prints:
```
storage.py:1:27  "/uploads" discards BASE
```

## Fix
Remove the leading slash, and validate untrusted components before joining. Resolve the result and check it stays inside the base.

## Usage
```sh
vetec storage.py
vetec --strict files/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report any unvalidated variable component |
| `--format json` | emit findings as JSON lines |
| `--fix-preview` | show the relative component |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: vetec
  run: vetec storage.py
```

## Limits
Values known only at runtime are not judged unless strict. Windows drive letters have extra rules not modelled.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
