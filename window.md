# coqec

coqec is a TypeScript utility that inspects YAML documents for child watch issues and returns a precise exit code.

coqec - child watch for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx coqec sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
coqec [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
coqec [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
coqec [repair] document #3: tabs are not allowed for indentation, only spaces
coqec [pass] document #4: anchors and aliases can expand exponentially (the billion la
coqec [repair] document #5: a document can hold several streams separated by ---
coqec [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
coqec [repair] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
coqec [note] document #8: the Norway problem: unquoted NO, off and y become booleans u
coqec [note] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
