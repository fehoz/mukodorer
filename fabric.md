# merur

I wrote merur after the third time slope sort in geographic coordinates broke a release; it is one Python file.

merur - slope sort for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
python -m merur sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
merur [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
merur [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
merur [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
merur [note] point #4: polygons that cross the antimeridian need special handling
merur [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
