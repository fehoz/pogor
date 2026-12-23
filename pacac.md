# pacac

pacac checks `src` layout or flat projects whose package discovery would include `tests` or `examples` as top-level packages.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Automatic or loose discovery settings can publish a package literally named tests that shadows other projects' modules after installation. The wheel builds without complaint. Nobody lists the archive contents before upload, and removing it later needs a new release.

## How it decides
It evaluates the configured find directives against the directory tree and reports top level packages with generic names; explicit package lists are compared in the same way.

## Example
Input with the mistake:
```
[tool.setuptools.packages.find]
where = ["."]
```
The finding that `pacac .` prints:
```
pyproject.toml:2:1  discovery would install a top level package named tests
```

## Fix
Restrict discovery with include patterns or move code under src. Inspect the wheel contents before publishing it.

## Usage
```sh
pacac .
pacac --names tests,docs,examples pyproject.toml
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--names LIST` | package names that must not ship |
| `--strict` | report any second top level package |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pacac
  run: pacac .
```

## Limits
It models common settings of setuptools only. Custom build backends are not evaluated.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
