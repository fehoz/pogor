# dugub

dugub audits mock assertions that call non-existent methods such as `called_once_with` without the `assert_` prefix.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
A mock creates any attribute on demand, so the misspelled check runs and passes whatever happened. The test protects nothing. It reads exactly like a real assertion, sometimes for years, while the behaviour quietly breaks.

## How it decides
It reports calls on mock objects to names resembling assertion methods but not defined, and bare attribute statements such as called; names such as assert_calls are reported as unknown too.

## Example
Input with the mistake:
```
m.send.called_once_with("x")
```
The finding that `dugub tests/` prints:
```
test_api.py:1:1  called_once_with is not an assertion and always passes
```

## Fix
Use assert_called_once_with and consider autospec so unknown names fail. Make the assertion fail once to prove it works.

## Usage
```sh
dugub tests/
dugub --strict test_api.py
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require spec or autospec on every mock |
| `--format json` | emit findings as JSON lines |
| `--ignore NAME` | accept a real method with such a name |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: dugub
  run: dugub tests/
```

## Limits
Objects not recognisably mocks may be skipped. Argument correctness is not verified.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
