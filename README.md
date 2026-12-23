# pogor

pogor is a collection of linter check specifications for Python: shared mutable state, async pitfalls, unsafe deserialisation, misleading tests and packaging metadata that ships the wrong thing.

## About
Python developers and release maintainers can use these checks to catch faults that the interpreter accepts but that behave badly later. Dynamic typing and late binding mean that many mistakes surface only on a particular path, a second call or a clean installation on someone else's machine. The pages cover language traps, concurrency and asyncio, resource handling, security sensitive calls, testing habits, and the metadata in pyproject.toml, setup.cfg and requirements files that decides what users actually receive.

## Conventions
Findings use the form path:line:column followed by a description, one per line. The exit status is 0 if nothing matched, 1 if something did, and 2 if a file has a syntax error or unreadable metadata. Security related findings are errors and the rest are warnings unless promoted. Output is ordered by path and then by position, so repeated runs compare cleanly. A trailing comment on the offending line can waive one concern, and waivers without a reason are counted separately.

A finding is one line, for example from `bulub`:
```
__init__.py:2:1  __version__ 1.2.0 differs from project version 1.3.0
```

## How to read a check page
Each page describes one fault, gives the failure it leads to, and states what the parser looks at. The example is deliberately small. Check the flags for project specific tuning and the limits to learn which dynamic constructs escape static reading.

The example on the `bulub` page starts from this input:
```
# pyproject.toml: version = "1.3.0"
__version__ = "1.2.0"
```
and every check is specified with the same command form and exit codes:
```sh
bulub .
echo $?   # 0 clean, 1 findings, 2 unreadable input
```

## Selected checks
- [bulub](https://raw.githubusercontent.com/fehoz/pogor/main/docs/bulub.md)
- [ceham](https://raw.githubusercontent.com/fehoz/pogor/main/docs/ceham.md)
- [curem](https://raw.githubusercontent.com/fehoz/pogor/main/docs/curem.md)
- [dugub](https://raw.githubusercontent.com/fehoz/pogor/main/docs/dugub.md)
- [galih](https://raw.githubusercontent.com/fehoz/pogor/main/docs/galih.md)
- [gekul](https://raw.githubusercontent.com/fehoz/pogor/main/gekul.md)
- [kozap](https://raw.githubusercontent.com/fehoz/pogor/main/kozap.md)
- [muvet](https://raw.githubusercontent.com/fehoz/pogor/main/muvet.md)
- [pacac](https://raw.githubusercontent.com/fehoz/pogor/main/pacac.md)
- [rufan](https://raw.githubusercontent.com/fehoz/pogor/main/rufan.md)
- [tanop](https://raw.githubusercontent.com/fehoz/pogor/main/tanop.md)
- [vetec](https://raw.githubusercontent.com/fehoz/pogor/main/vetec.md)
- [zojup](https://raw.githubusercontent.com/fehoz/pogor/main/docs/zojup.md)

## Scope
The checks parse files and do not import or execute your code. Type checking, formatting and import sorting belong to other tools. Packaging pages inspect declared metadata and do not download or build distributions unless a page says an existing archive is read.

## FAQ
**Which Python versions are assumed?**
Current supported releases of Python 3. Pages mention a version flag where behaviour changed between releases.

**Are notebooks checked?**
Only plain source files are read. Export notebook code to a module first if you want it covered.

**Why is test code included?**
Faults in tests can hide faults in the product. Several pages are written specifically for test files.

## Status
The pages in this repository are specifications. They state what each check reports and why; no packaged release exists.

## License
MIT. See `LICENSE`.
