# medow

medow checks `mock.patch` targets that patch where a function is defined instead of where it was imported.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
A module that did from x import f holds its own reference, so patching x.f leaves it calling the real function. Tests hit the network or pass for the wrong reason. The patch string looks correct, and the patch silently replaces nothing that matters.

## How it decides
It resolves each patch path and compares it with the import style in the module under test Decorator, context manager and object forms are all read.

## Example
Input with the mistake:
```
# app/notify.py: from smtp import send
@patch("smtp.send")
def test_notify(m):
    notify()
```
The finding that `medow --src app tests/` prints:
```
test_mail.py:2:8  app.notify holds its own send, patch app.notify.send
```

## Fix
Patch the name in the module that looks it up. Assert the mock was called to prove it took effect.

## Usage
```sh
medow --src app tests/
medow test_mail.py --src src
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--src DIR` | root of the code under test |
| `--strict` | report ambiguous targets |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: medow
  run: medow --src app tests/
```

## Limits
Which module the test exercises is inferred from imports and naming. Dynamic imports are not resolved.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
