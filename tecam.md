# tecam

tecam finds `setup.py` files that perform network calls, file writes or subprocess execution at build time.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Installing a source distribution runs this code on the user's machine, where offline or sandboxed builds fail and unexpected actions occur. The author's environment has everything available. Little review goes into build scripts, and users lose trust in a package that behaves oddly.

## How it decides
It scans module level code and custom command classes for network, process and write operations; imports used only for metadata reading are ignored.

## Example
Input with the mistake:
```
import urllib.request
urllib.request.urlretrieve(URL, "data.bin")
```
The finding that `tecam setup.py` prints:
```
setup.py:2:1  setup.py downloads a file during build
```

## Fix
Ship needed data in the distribution or fetch it at first use with consent. Keep the build free of side effects.

## Usage
```sh
tecam setup.py
tecam --strict packages/*/setup.py
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report reading environment variables |
| `--allow CALL` | permit a specific function |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: tecam
  run: tecam setup.py
```

## Limits
Calls hidden in imported helper modules are followed only within the project. Compiled extension build steps are not analysed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
