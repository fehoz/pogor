# tokul

tokul lints data files read at runtime through `__file__` paths that are not declared as package data.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The files exist in the source checkout, so everything works in development, then an installed wheel lacks the template or JSON file and raises at first use. Editable installs hide the gap entirely. The error reaches users, while the maintainers see no failure in their own runs.

## How it decides
It collects non-Python paths opened relative to the module and checks them against package data and manifest settings; resource access through the standard loader is accepted.

## Example
Input with the mistake:
```
HERE = Path(__file__).parent
SCHEMA = (HERE / "schema.json").read_text()
```
The finding that `tokul src/` prints:
```
loader.py:2:18  schema.json is not included in the built package
```

## Fix
Declare the file as package data and load it with importlib.resources. Install the built wheel in a clean environment to test.

## Usage
```sh
tokul src/
tokul --config pyproject.toml loader.py
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--config FILE` | packaging configuration to consult |
| `--strict` | require importlib.resources over __file__ |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: tokul
  run: tokul src/
```

## Limits
Paths computed from variables are not resolved. Backends that include all tracked files may make the finding unnecessary.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
