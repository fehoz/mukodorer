# lapub

I wrote lapub after the third time slope trace in geographic coordinates broke a release; it is one Python file.

lapub - slope trace for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m lapub sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
lapub [repair] point #1: GeoJSON puts longitude before latitude, the reverse of most 
lapub [repair] point #2: polygons that cross the antimeridian need special handling
lapub [pass] point #3: ring winding order matters in GeoJSON RFC 7946
lapub [note] point #4: degrees-minutes-seconds strings use several symbol conventio
lapub [note] point #5: WGS84 and web mercator coordinates look alike but are not in
lapub [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
lapub [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
lapub [note] point #8: polygons that cross the antimeridian need special handling
lapub [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lapub only handles slope trace for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
