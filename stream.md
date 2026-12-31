# rutoq

rutoq is a TypeScript utility that inspects version strings for breaking diff issues and returns a precise exit code.

rutoq - breaking diff for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rutoq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
rutoq [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
rutoq [repair] version #2: leading zeros in numeric fields are invalid
rutoq [note] version #3: build metadata after + is ignored for precedence
rutoq [repair] version #4: pre-release versions sort before the release with the same c
rutoq [note] version #5: numeric pre-release identifiers compare numerically, others 
rutoq [repair] version #6: a leading v is common in tags but not part of the semver gra
rutoq [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
rutoq [repair] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rutoq only handles breaking diff for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
