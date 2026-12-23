# kamir

kamir lints use of the `random` module to create tokens, passwords or session identifiers.

It is one of the checks for Python source and packaging files specified in the pogor collection.

## Why
The default generator is predictable once enough output is observed, so reset links and session ids can be guessed. The values look random in every test. The safer module is right next door in the standard library, so an attacker who collects a few values gains access.

## How it decides
It reports random functions whose results flow into names suggesting secrets; both direct calls and aliased imports are matched.

## Example
Input with the mistake:
```
token = "".join(random.choice(ALPHA) for _ in range(32))
```
The finding that `kamir auth.py` prints:
```
auth.py:1:17  random.choice is not suitable for a secret token
```

## Fix
Use the secrets module, such as secrets.token_urlsafe. Generate at least thirty two random bytes.

## Usage
```sh
kamir auth.py
kamir --names token,secret,otp accounts/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--names LIST` | variable fragments that mark secrets |
| `--strict` | report random inside any auth module |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: kamir
  run: kamir auth.py
```

## Limits
Secret purpose is inferred from names. SystemRandom instances are accepted.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
