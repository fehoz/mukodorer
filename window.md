# zexej

zexej is a Python utility that inspects Dockerfiles for bridge watch issues and returns a precise exit code.

zexej - bridge watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m zexej sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
zexej [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
zexej [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
zexej [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
zexej [note] instruction #4: build arguments declared before FROM are only visible to FRO
zexej [note] instruction #5: a .dockerignore file controls what reaches the build context
zexej [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zexej only handles bridge watch for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

zexej only handles bridge watch for Dockerfiles. Anything else is left to other tools.
