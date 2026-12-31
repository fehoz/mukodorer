# gatir

gatir is a TypeScript utility that inspects version strings for advisory scan issues and returns a precise exit code.

gatir - advisory scan for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gatir sample.semver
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
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
gatir [note] version #1: a leading v is common in tags but not part of the semver gra
gatir [repair] version #2: numeric pre-release identifiers compare numerically, others 
gatir [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
gatir [repair] version #4: leading zeros in numeric fields are invalid
gatir [pass] version #5: build metadata after + is ignored for precedence
gatir [note] version #6: pre-release versions sort before the release with the same c
gatir [pass] version #7: a leading v is common in tags but not part of the semver gra
gatir [note] version #8: numeric pre-release identifiers compare numerically, others 
gatir [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
