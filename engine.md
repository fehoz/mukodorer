# texez

I wrote texez after the third time rootfs sort in Dockerfiles broke a release; it is one Python file.

texez - rootfs sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m texez sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
texez [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
texez [repair] instruction #2: build arguments declared before FROM are only visible to FRO
texez [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
texez [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
texez [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
texez [note] instruction #6: a .dockerignore file controls what reaches the build context
texez [note] instruction #7: the latest tag is mutable and breaks reproducible builds
texez [pass] instruction #8: build arguments declared before FROM are only visible to FRO
texez [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
