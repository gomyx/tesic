# tesic

The tesic CLI checks the Msg-ID field of incoming mail and signals the verdict through its process status.

tesic: a Msg-ID field validator for mail

## How to invoke

```sh
python -m tesic sample.email
```
As a library:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Why it exists

Some context: an address can be well formed while no inbox sits behind it. Header lines also have to wrap before reaching 998 characters.

## Setup

```sh
pip install git+https://github.com/gomyx/tesic
```
One stdlib-only file for Python 3.10+.

## Checks performed

- A name shown beside an address needs quotation marks if it has commas.
- Non-ASCII addresses only work when every hop handles SMTPUTF8.
- The standard treats the part before @ as case-sensitive, though real systems rarely do.
- Many mail hosts, but not every one, accept the user+tag form.

## Command options

| Switch | Behaviour |
|---|---|
| `--limit N` | examine no more than N addresses |
| `--write` | save repairs to <input>.fixed |
| `--silent` | mute; rely on return code |
| `--format ndjson` | one JSON record per problem |
| `--fail-fast` | halt on the earliest problem |

## Limitations

Accuracy and repeatability come ahead of raw speed.

## Common queries

**Is report order repeatable?**
Results are sorted by location first and rule name second.

**Does it alter my source mail data?**
It does not. With `--write`, output goes to a new file and the source stays untouched.


## Contributing

Spotted a wrong result? Send the file that triggered it; nothing else is required.

## Background on mail addresses and headers

An address can be well formed while no inbox sits behind it. Header lines have to wrap before reaching 998 characters. Shown names with commas need quotation marks. Non-ASCII addresses require SMTPUTF8 along the whole route. The standard treats the part before @ as case-sensitive, though real systems rarely do. Many mail hosts, but not every one, accept the user+tag form.

## Example output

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
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Results come out sorted and repeatable. Checking is rigorous unless you relax it with switches. Results use stdout, errors stderr.

## Release history

- v0.1.0: first tagged version.

## Further reading

- [Downloads](https://github.com/gomyx/tesic/releases) plus the [project wiki](https://github.com/gomyx/tesic/wiki)
