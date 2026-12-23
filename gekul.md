# gekul

gekul finds closures created in loops that capture the loop variable and all see its final value.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Python looks up the variable when the function runs, not when it is created, so every callback acts on the last item. Buttons, scheduled jobs and lambdas all misbehave the same way. The loop reads as if each closure had its own copy, although each was created during a different pass.

## How it decides
It reports lambdas or nested functions defined in a loop that reference the loop target and are stored or passed on without binding it; comprehensions that build lists of functions are included.

## Example
Input with the mistake:
```
jobs = []
for name in names:
    jobs.append(lambda: send(name))
```
The finding that `gekul handlers.py` prints:
```
handlers.py:3:30  lambda captures loop variable name by reference
```

## Fix
Bind the value with a default argument or functools.partial. Call each callback in a test and compare the results.

## Usage
```sh
gekul handlers.py
gekul --strict pkg/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report closures called immediately too |
| `--ignore-func NAME` | functions that invoke callbacks at once |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: gekul
  run: gekul handlers.py
```

## Limits
It cannot always tell whether a callback is stored or run within the same iteration. Captures through object attributes are not followed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
