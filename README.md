# tesic

tesic is a Python utility that inspects email addresses and headers for message id issues and returns a precise exit code.

tesic - message id for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/tesic/releases) and [wiki](https://github.com/gomyx/tesic/wiki)

## Running it

```sh
python -m tesic sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/tesic
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
tesic [repair] address #1: a valid syntax says nothing about whether the mailbox exists
tesic [pass] address #2: header lines must be folded under 998 characters
tesic [pass] address #3: display names with commas must be quoted
tesic [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
tesic [note] address #5: the local part is case-sensitive by spec but almost never in
tesic [note] address #6: plus addressing (user+tag) is supported by many providers bu
tesic [note] address #7: a valid syntax says nothing about whether the mailbox exists
tesic [note] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
