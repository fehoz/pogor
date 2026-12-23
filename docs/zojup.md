# zojup

zojup checks SQL statements built with f-strings or `%` formatting and passed to a database cursor.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Values inserted into the text can change the meaning of the query, which allows data theft or deletion. Names with apostrophes also break it. The formatted string reads more clearly than placeholders, which makes it tempting, so the flaw remains until someone tries hostile input.

## How it decides
It reports execute and executemany arguments that are f-strings, concatenations or format calls containing variables; executescript calls with built text are reported too.

## Example
Input with the mistake:
```
cur.execute(f"SELECT * FROM u WHERE name = '{name}'")
```
The finding that `zojup repo.py` prints:
```
repo.py:1:13  query text is built from variable name
```

## Fix
Use driver placeholders and pass values as the second argument. Placeholders also handle quoting of awkward names correctly.

## Usage
```sh
zojup repo.py
zojup --strict dao/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report constant concatenation |
| `--methods LIST` | execution method names |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: zojup
  run: zojup repo.py
```

## Limits
Identifiers such as table names cannot use placeholders and need allow lists. Queries assembled far from the call are not traced.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
