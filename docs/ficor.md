# ficor

ficor finds `str.strip`, `lstrip` or `rstrip` calls whose multi-character argument is meant as a prefix or suffix but is treated as a set of characters.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The argument of these methods is a set of characters, not a substring, so `"report.txt".rstrip(".txt")` also eats the final t of the stem. The result is right for most test names and wrong for the few that end in one of those letters. Reviewers read the call as removing a suffix, which is what the author meant.

## How it decides
It inspects calls to the three strip methods on string values and looks at literal arguments of two or more characters. A finding is raised when the argument looks like an extension, a path part or a word instead of a list of separators.

## Example
Input with the mistake:
```
name = "report.txt"
stem = name.rstrip(".txt")
print(stem)
```
The finding that `ficor src/` prints:
```
rename.py:2:8  rstrip(".txt") strips the characters . t x, not the suffix; use removesuffix
```

## Fix
Use `str.removesuffix` or `str.removeprefix`, available since Python 3.9, or slice after checking with `endswith`. The function then receives a fresh object on every call.

## Usage
```sh
ficor src/
ficor --min-length 3 tools/rename.py
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--min-length N` | only report arguments of at least N characters |
| `--allow-chars SET` | accept arguments made only of these characters |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: ficor
  run: ficor src/
```

## Limits
Arguments held in variables are not examined, since their content is unknown. Calls on bytes objects follow the same rule but are reported only in strict mode.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
