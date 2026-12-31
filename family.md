# rixun

rixun is a TypeScript utility that inspects YAML documents for override sort issues and returns a precise exit code.

rixun - override sort for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rixun sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
rixun [note] document #1: a document can hold several streams separated by ---
rixun [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
rixun [note] document #3: anchors and aliases can expand exponentially (the billion la
rixun [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
rixun [pass] document #5: tabs are not allowed for indentation, only spaces
rixun [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
rixun [note] document #7: a document can hold several streams separated by ---
rixun [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
