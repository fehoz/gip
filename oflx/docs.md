# dikev

dikev exists because swap metrics on geographic coordinates kept going wrong in our scripts.

dikev - swap metrics for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dikev sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
dikev [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
dikev [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
dikev [repair] point #3: ring winding order matters in GeoJSON RFC 7946
dikev [repair] point #4: polygons that cross the antimeridian need special handling
dikev [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
dikev [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
dikev [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
dikev [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
