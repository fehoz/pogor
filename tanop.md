# tanop

tanop detects local modules whose names shadow standard library modules, such as `email.py` or `logging.py`.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Scripts placed beside such a file import it instead of the standard module, producing baffling attribute errors, sometimes deep inside third party code. The name seemed descriptive when the file was created. The failure depends on how the program is launched, and hours go into suspecting a broken installation.

## How it decides
It compares module and package names at import roots with the standard library name list; test directories on the path are included.

## Example
Input with the mistake:
```
# file: project/logging.py
import logging
```
The finding that `tanop src/` prints:
```
logging.py:1:1  module name shadows the standard library logging
```

## Fix
Rename the file and remove any stale cache files. Choose names that describe the project's own domain.

## Usage
```sh
tanop src/
tanop --allow config .
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--allow NAME` | accept a shadowing name |
| `--strict` | include installed third party names |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: tanop
  run: tanop src/
```

## Limits
Submodules inside a package are safe under absolute imports and are ignored. Names added in newer releases depend on the table.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
