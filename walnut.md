# jukof

jukof is a TypeScript utility that inspects version strings for reset scan issues and returns a precise exit code.

jukof - reset scan for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx jukof sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
jukof [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
jukof [repair] version #2: a leading v is common in tags but not part of the semver gra
jukof [pass] version #3: leading zeros in numeric fields are invalid
jukof [note] version #4: numeric pre-release identifiers compare numerically, others 
jukof [pass] version #5: build metadata after + is ignored for precedence
jukof [repair] version #6: pre-release versions sort before the release with the same c
jukof [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
jukof [note] version #8: a leading v is common in tags but not part of the semver gra
jukof [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jukof only handles reset scan for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
