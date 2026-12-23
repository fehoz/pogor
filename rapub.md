# rapub

rapub checks `async def` functions for blocking calls such as `time.sleep` or synchronous HTTP requests.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The call freezes the whole event loop, so every other coroutine waits. Under light load the delay is invisible, and under traffic latency and timeouts spread. The line looks like any other call, so unrelated requests start failing at the same moment.

## How it decides
It matches calls inside coroutines against a list of known blocking functions, excluding those passed to to_thread or an executor; synchronous file and database clients can be added by name.

## Example
Input with the mistake:
```
async def poll():
    time.sleep(5)
```
The finding that `rapub app/` prints:
```
server.py:2:5  time.sleep blocks the event loop inside poll
```

## Fix
Await the asynchronous equivalent, such as asyncio.sleep, or run the call in a worker thread.

## Usage
```sh
rapub app/
rapub --blocking requests.get,time.sleep server.py
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--blocking LIST` | functions treated as blocking |
| `--strict` | also report builtin open and file reads |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: rapub
  run: rapub app/
```

## Limits
Blocking work inside third party functions is not known unless listed. CPU heavy loops are not measured.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
