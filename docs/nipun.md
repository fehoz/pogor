# nipun

nipun lints `pytest.raises` blocks that contain several statements, so an early failure satisfies the test.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
If a setup line raises the expected type, the block exits successfully and the call under test never runs. The test stays green after the behaviour breaks. The indented block looks like a natural scope, so the regression reaches release without warning.

## How it decides
It counts statements inside raises and assertRaises contexts and reports blocks with more than one call; nested functions inside the block are not counted.

## Example
Input with the mistake:
```
with pytest.raises(ValueError):
    cfg = load(path)
    cfg.validate()
```
The finding that `nipun tests/` prints:
```
test_parse.py:1:1  raises block holds 2 calls
```

## Fix
Keep setup outside and leave only the single call expected to raise. Matching on the message makes the intent even clearer.

## Usage
```sh
nipun tests/
nipun --strict test_parse.py
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require a match argument |
| `--max N` | statements allowed inside the block |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: nipun
  run: nipun tests/
```

## Limits
A single line with nested calls has the same weakness and is not split. It cannot know which call should raise.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
