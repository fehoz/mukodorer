# diwuf

I wrote diwuf after the third time dev score in version strings broke a release; it is one TypeScript file.

diwuf - dev score for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
npx diwuf sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
diwuf [repair] version #1: build metadata after + is ignored for precedence
diwuf [note] version #2: a leading v is common in tags but not part of the semver gra
diwuf [repair] version #3: numeric pre-release identifiers compare numerically, others 
diwuf [note] version #4: pre-release versions sort before the release with the same c
diwuf [note] version #5: leading zeros in numeric fields are invalid
diwuf [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
diwuf [pass] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
