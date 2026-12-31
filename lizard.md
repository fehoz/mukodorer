# qikof

qikof is a Python utility that inspects Dockerfiles for volume audit issues and returns a precise exit code.

qikof - volume audit for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qikof sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
qikof [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
qikof [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
qikof [pass] instruction #3: build arguments declared before FROM are only visible to FRO
qikof [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
qikof [note] instruction #5: a .dockerignore file controls what reaches the build context
qikof [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
qikof [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
qikof [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
