# benuh

benuh finds `tempfile.mktemp` calls that return a name without creating the file.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Another process can create a file or link at that name between the call and the open, redirecting the write. The function is deprecated for this reason. The race almost never occurs on a developer machine, so the fault survives every ordinary test run.

## How it decides
It reports any reference to mktemp from the tempfile module, including aliased imports; both attribute access and from imports are detected.

## Example
Input with the mistake:
```
path = tempfile.mktemp()
open(path, "w").write(data)
```
The finding that `benuh export.py` prints:
```
export.py:1:8  mktemp only picks a name and is open to races
```

## Fix
Use NamedTemporaryFile or mkstemp, which create the file atomically. Remember to delete the file when it is no longer needed.

## Usage
```sh
benuh export.py
benuh --strict src/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report gettempdir joined with fixed names |
| `--format json` | emit findings as JSON lines |
| `--quiet` | summary only |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: benuh
  run: benuh export.py
```

## Limits
Custom temporary naming schemes are not recognised without strict mode. File permissions are not checked.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
