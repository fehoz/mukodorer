# soceq

soceq is a Python utility that inspects Dockerfiles for image watch issues and returns a precise exit code.

soceq - image watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m soceq sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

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

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
soceq [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
soceq [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
soceq [note] instruction #3: the latest tag is mutable and breaks reproducible builds
soceq [note] instruction #4: build arguments declared before FROM are only visible to FRO
soceq [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
soceq [note] instruction #6: a .dockerignore file controls what reaches the build context
soceq [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
soceq [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
soceq [pass] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

soceq only handles image watch for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
