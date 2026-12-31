# kiqor

I wrote kiqor after the third time tin scan in geographic coordinates broke a release; it is one Python file.

kiqor - tin scan for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kiqor sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
kiqor [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
kiqor [note] point #2: ring winding order matters in GeoJSON RFC 7946
kiqor [pass] point #3: polygons that cross the antimeridian need special handling
kiqor [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
kiqor [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
kiqor [note] point #6: degrees-minutes-seconds strings use several symbol conventio
kiqor [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
kiqor [repair] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kiqor only handles tin scan for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
