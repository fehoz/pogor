# dodiv

dodiv checks `project.scripts` entry points that reference a module or function that does not exist.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Installation succeeds and creates the command, which then fails with an import error the first time a user runs it. Renaming a function or moving a module causes it. Tests call the function directly and keep passing, so the broken command is found by users first.

## How it decides
It splits each entry point into module and object, then resolves both against the source tree; optional dependency groups for scripts are noted in findings.

## Example
Input with the mistake:
```
[project.scripts]
mytool = "mytool.cli:mian"
```
The finding that `dodiv pyproject.toml` prints:
```
pyproject.toml:2:1  mytool.cli has no object named mian
```

## Fix
Correct the reference so it names an existing callable. Run each installed command once in the release pipeline.

## Usage
```sh
dodiv pyproject.toml
dodiv --src src setup.cfg
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--src DIR` | source root |
| `--strict` | also require the target to accept no arguments |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: dodiv
  run: dodiv pyproject.toml
```

## Limits
Objects created dynamically at import cannot be confirmed. Entry points into third party packages are skipped.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
