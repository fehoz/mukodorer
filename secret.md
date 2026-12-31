# beten

I wrote beten after the third time weight map in DNS records broke a release; it is one TypeScript file.

beten - weight map for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx beten sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
beten [repair] record #1: a CNAME cannot coexist with other records at the same name
beten [repair] record #2: TXT records longer than 255 bytes are split into several str
beten [note] record #3: trailing dots make a name absolute; without one it may be co
beten [repair] record #4: wildcard records do not match names that exist with other ty
beten [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
beten [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
beten [pass] record #7: a CNAME cannot coexist with other records at the same name
beten [note] record #8: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
