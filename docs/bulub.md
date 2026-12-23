# bulub

bulub checks `pyproject.toml` `[project]` metadata for a static version that disagrees with `__version__` in the package.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Releases are published with one number while the running code reports another, which confuses support and breaks version gating. It happens when only one place is bumped. Each file looks correct alone, and package indexes then list the wrong release forever.

## How it decides
It reads the project version and searches the top level package for a literal __version__ assignment; dynamic version declarations are detected and skipped.

## Example
Input with the mistake:
```
# pyproject.toml: version = "1.3.0"
__version__ = "1.2.0"
```
The finding that `bulub .` prints:
```
__init__.py:2:1  __version__ 1.2.0 differs from project version 1.3.0
```

## Fix
Keep one source, using importlib.metadata or a dynamic version setting. Add a release test that compares the two values.

## Usage
```sh
bulub .
bulub --package mylib pyproject.toml
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--package NAME` | import package to inspect |
| `--strict` | also compare the changelog heading |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: bulub
  run: bulub .
```

## Limits
Versions computed at build time are not evaluated. Tags in version control are not compared.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
