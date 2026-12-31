# cesep

I wrote cesep after the third time directive trace in YAML documents broke a release; it is one TypeScript file.

cesep - directive trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx cesep sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
cesep [note] document #1: tabs are not allowed for indentation, only spaces
cesep [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
cesep [pass] document #3: a document can hold several streams separated by ---
cesep [note] document #4: anchors and aliases can expand exponentially (the billion la
cesep [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
cesep [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
cesep [pass] document #7: tabs are not allowed for indentation, only spaces
cesep [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
cesep [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cesep only handles directive trace for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
