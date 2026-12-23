# jaziw

jaziw checks `requirements.txt` files for requirements without any version constraint or hash.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
An unpinned line installs whatever is newest at build time, so two builds of the same commit can differ and break overnight. The file looks complete because every package is listed. Failures appear far from any code change, and reproducing the earlier build becomes guesswork.

## How it decides
It parses requirement lines, following -r includes, and reports names without == or a direct URL revision; editable and local path entries are ignored.

## Example
Input with the mistake:
```
flask
requests>=2
```
The finding that `jaziw requirements.txt` prints:
```
requirements.txt:1:1  flask is not pinned
```

## Fix
Generate a fully pinned file from your direct dependencies and commit it. Refresh the pins on a regular schedule.

## Usage
```sh
jaziw requirements.txt
jaziw --require-hashes requirements/*.txt
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--require-hashes` | demand --hash on every line |
| `--ignore NAME` | packages left floating on purpose |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: jaziw
  run: jaziw requirements.txt
```

## Limits
Constraint files supplied on the command line at install time are not seen. It does not check for newer releases.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
