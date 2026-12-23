# sineh

sineh checks classes that define mutable class attributes shared unintentionally by all instances.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
A list or dictionary assigned in the class body exists once, so data added through one object appears in every other. It surfaces when a second instance is created. The declaration resembles per instance fields in other languages, and carts or settings mix between different users.

## How it decides
It reports class level container literals that methods mutate through self. ClassVar annotations and dataclass field factories pass; augmented assignment through self is also counted.

## Example
Input with the mistake:
```
class Cart:
    items = []
    def add(self, x):
        self.items.append(x)
```
The finding that `sineh models.py` prints:
```
models.py:2:5  items is shared by all Cart instances
```

## Fix
Create the container in __init__ on self. Annotate genuine shared constants as ClassVar.

## Usage
```sh
sineh models.py
sineh --strict domain/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report unmutated containers as well |
| `--allow-classvar` | accept names annotated ClassVar |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: sineh
  run: sineh models.py
```

## Limits
Mutation from outside the class is not observed. Framework classes that copy attributes per instance need waivers.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
