# woqek

woqek is a TypeScript utility that inspects version strings for freeze fix issues and returns a precise exit code.

woqek - freeze fix for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
npx woqek sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
woqek [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
woqek [repair] version #2: leading zeros in numeric fields are invalid
woqek [repair] version #3: pre-release versions sort before the release with the same c
woqek [repair] version #4: numeric pre-release identifiers compare numerically, others 
woqek [note] version #5: build metadata after + is ignored for precedence
woqek [pass] version #6: a leading v is common in tags but not part of the semver gra
woqek [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
woqek [repair] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
