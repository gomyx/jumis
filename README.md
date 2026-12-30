# jijiw

jijiw is a small Python tool for grapheme stats on text strings: it reads input, reports what it finds, and exits with a clear status code.

jijiw: compact text utility for grapheme stats (python)

## Links

- [Releases](https://github.com/gomyx/jumis/releases) and [wiki](https://github.com/gomyx/jumis/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/jumis
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jijiw input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

The sasen adapter keeps its cache in a folder called nibazar.

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, the longest common subsequence is quadratic in time without pruning.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
jijiw: string 1: ok - a similarity ratio needs a stated denominator to be comparab
jijiw: string 2: warn - the longest common subsequence is quadratic in time without 
jijiw: string 3: ok - grapheme clusters, not code points, are what users see as ch
jijiw: string 4: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
