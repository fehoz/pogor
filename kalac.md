# kalac

kalac audits archive extraction with `tarfile.extractall` that does not filter member paths.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
A crafted archive can contain names with parent directory parts or absolute paths and overwrite files outside the target folder. Trusted archives behave normally, so testing never shows it. One call hides all the file writes, and the damage may include replacing startup scripts.

## How it decides
It reports extractall and extract calls on tar objects without a filter argument or prior validation of member names; both compressed and plain archive modes are covered.

## Example
Input with the mistake:
```
with tarfile.open(path) as t:
    t.extractall(dest)
```
The finding that `kalac install.py` prints:
```
install.py:2:5  extractall without a filter allows path traversal
```

## Fix
Pass filter="data" on versions that support it, or validate each member before extraction. Extract into an empty directory as a further safeguard.

## Usage
```sh
kalac install.py
kalac --strict tools/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require the data filter specifically |
| `--target VERSION` | interpreter version for default behaviour |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: kalac
  run: kalac install.py
```

## Limits
Manual validation written in an unusual way may not be recognised. Zip handling has its own safeguards and is not judged here.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
