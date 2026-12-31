# deqak

I wrote deqak after the third time mapping summary in YAML documents broke a release; it is one TypeScript file.

deqak - mapping summary for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
npx deqak sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
deqak [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
deqak [repair] document #2: the Norway problem: unquoted NO, off and y become booleans u
deqak [pass] document #3: tabs are not allowed for indentation, only spaces
deqak [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
deqak [pass] document #5: a document can hold several streams separated by ---
deqak [pass] document #6: anchors and aliases can expand exponentially (the billion la
deqak [pass] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
