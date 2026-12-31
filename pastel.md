# dofum

dofum is a TypeScript utility that inspects YAML documents for dash lint issues and returns a precise exit code.

dofum - dash lint for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dofum sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
dofum [repair] document #1: anchors and aliases can expand exponentially (the billion la
dofum [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dofum [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
dofum [note] document #4: a document can hold several streams separated by ---
dofum [repair] document #5: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

dofum only handles dash lint for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
