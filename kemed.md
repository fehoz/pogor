# kemed

kemed checks `__init__` methods of subclasses that never call `super().__init__()`.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Base class state is left unset, so inherited methods fail with missing attribute errors later and far from the constructor. Cooperative multiple inheritance also breaks. The subclass works for the features it overrides, far from the constructor that skipped the step.

## How it decides
It reports classes with a non-object base whose __init__ lacks a call to super or the base initialiser on some path; every branch through the initialiser is followed.

## Example
Input with the mistake:
```
class Dialog(Widget):
    def __init__(self, t):
        self.title = t
```
The finding that `kemed models/` prints:
```
widgets.py:2:5  Dialog.__init__ does not call Widget.__init__
```

## Fix
Call super().__init__() with the arguments the base requires. Add a test that uses an inherited method.

## Usage
```sh
kemed models/
kemed --ignore-base Protocol widgets.py
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--ignore-base NAME` | bases without state |
| `--strict` | require super rather than naming the base |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: kemed
  run: kemed models/
```

## Limits
It cannot see whether the base initialiser does anything when it is defined elsewhere. Exception subclasses are exempt.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
