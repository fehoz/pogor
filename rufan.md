# rufan

rufan detects `--extra-index-url` in requirements or pip configuration alongside private package names.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
pip treats all indexes as equal and may choose a higher version of a private name published on the public index. An attacker can register that name and have it installed. The extra line looks like a harmless convenience, so the build runs foreign code with full access.

## How it decides
It reports extra index settings and lists requirements whose names match the private prefix list; trusted host options are mentioned alongside the index.

## Example
Input with the mistake:
```
--extra-index-url https://pkg.example.com/simple
acme-billing==1.0
```
The finding that `rufan requirements.txt` prints:
```
requirements.txt:1:1  extra index allows acme-billing to come from another source
```

## Fix
Use a single index that proxies public packages, and pin hashes. Also reserve the private names on the public index.

## Usage
```sh
rufan requirements.txt
rufan --private-prefix acme- pip.conf
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--private-prefix TEXT` | prefix of internal packages |
| `--strict` | report any extra index |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: rufan
  run: rufan requirements.txt
```

## Limits
Environment variables that set indexes are not read. It does not query the public index.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
