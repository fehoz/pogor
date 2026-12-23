# pizat

pizat detects `pickle.load` or `pickle.loads` applied to data from sockets, requests or downloaded files.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
Unpickling can execute arbitrary code chosen by whoever produced the bytes. A cache or queue that others can write to becomes a way into the process. The call looks like ordinary deserialisation, especially where the bytes come from a shared store.

## How it decides
It traces arguments of pickle, shelve and similar loaders back to network, request or external file sources within the function; calls through Unpickler objects are matched as well.

## Example
Input with the mistake:
```
def handle(request):
    return pickle.loads(request.body)
```
The finding that `pizat server.py` prints:
```
server.py:2:12  pickle loads data taken from the request
```

## Fix
Exchange data as JSON or another format that cannot run code. Validate the decoded structure before using it.

## Usage
```sh
pizat server.py
pizat --strict api/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report every pickle load |
| `--sources LIST` | extra names treated as untrusted |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pizat
  run: pizat server.py
```

## Limits
Flows across modules are not traced. Signing the payload reduces risk but is not recognised.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
