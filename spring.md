# vicus

I wrote vicus after the third time spaces stats in version strings broke a release; it is one TypeScript file.

vicus - spaces stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, leading zeros in numeric fields are invalid.

## Running it

```sh
npx vicus sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
vicus [repair] version #1: build metadata after + is ignored for precedence
vicus [pass] version #2: leading zeros in numeric fields are invalid
vicus [pass] version #3: pre-release versions sort before the release with the same c
vicus [pass] version #4: numeric pre-release identifiers compare numerically, others 
vicus [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
vicus [note] version #6: a leading v is common in tags but not part of the semver gra
vicus [note] version #7: build metadata after + is ignored for precedence
vicus [repair] version #8: leading zeros in numeric fields are invalid
vicus [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vicus only handles spaces stats for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vicus only handles spaces stats for version strings. Anything else is left to other tools.
