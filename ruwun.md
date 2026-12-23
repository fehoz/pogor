# ruwun

ruwun audits project dependencies pinned with `==` in a library's published metadata.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Exact pins force every application that installs the library to use that one version, causing resolver conflicts and blocking security updates. The library's own tests pass with the pin. Users discover the problem at install time, long after the library author has moved on.

## How it decides
It reads project.dependencies and install_requires and reports exact or arbitrary equality specifiers; compatible release operators are treated as ranges.

## Example
Input with the mistake:
```
dependencies = [
  "requests==2.31.0",
]
```
The finding that `ruwun pyproject.toml` prints:
```
pyproject.toml:2:3  library pins requests to one exact version
```

## Fix
Declare a compatible range and keep exact pins in a separate lock file. Test against both the lowest and highest supported versions.

## Usage
```sh
ruwun pyproject.toml
ruwun --allow mylib-core setup.cfg
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--allow NAME` | tightly coupled packages that may be pinned |
| `--application` | skip for deployable applications |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: ruwun
  run: ruwun pyproject.toml
```

## Limits
It cannot always tell a library from an application. Upper bounds are not judged.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
