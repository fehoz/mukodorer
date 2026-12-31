# henub

I wrote henub after the third time bind trace in Dockerfiles broke a release; it is one Python file.

henub - bind trace for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m henub sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
henub [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
henub [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
henub [note] instruction #3: the latest tag is mutable and breaks reproducible builds
henub [repair] instruction #4: build arguments declared before FROM are only visible to FRO
henub [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
henub [repair] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
