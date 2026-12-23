# nikuw

nikuw finds `yaml.load` calls made without a safe loader.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Some loaders construct arbitrary Python objects from tags in the document, so a crafted configuration file can run code. Older examples online use the short form. The data is assumed to be plain settings, and nothing in review flags an ordinary looking file.

## How it decides
It reports calls to yaml.load, load_all and unsafe_load whose loader is not SafeLoader or CSafeLoader; aliased imports of the module are resolved first.

## Example
Input with the mistake:
```
import yaml
cfg = yaml.load(f, Loader=yaml.Loader)
```
The finding that `nikuw config.py` prints:
```
config.py:2:7  yaml.load uses a loader that can build arbitrary objects
```

## Fix
Call yaml.safe_load or pass SafeLoader. Treat configuration from others as untrusted input.

## Usage
```sh
nikuw config.py
nikuw --strict loaders/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report FullLoader |
| `--fix-preview` | show the safe_load form |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: nikuw
  run: nikuw config.py
```

## Limits
Custom loader subclasses are judged by their direct base only. Other YAML libraries have different APIs and are skipped.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
