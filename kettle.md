# hijud

I wrote hijud after the third time mounts watch in Dockerfiles broke a release; it is one Python file.

hijud - mounts watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m hijud sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
hijud [note] instruction #1: a .dockerignore file controls what reaches the build context
hijud [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
hijud [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
hijud [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
hijud [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
hijud [repair] instruction #6: build arguments declared before FROM are only visible to FRO
hijud [repair] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hijud only handles mounts watch for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
