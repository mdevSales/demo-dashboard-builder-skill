# GeoJSON Sources

Where to get real geographic data. Hand-drawn SVG polygons look fake — always use census-accurate GeoJSON.

## US States (continental + AK + HI + PR)

```
https://raw.githubusercontent.com/PublicaMundi/MappingAPI/master/data/geojson/us-states.json
```

Each feature has `properties.name` (state name) and `id` (FIPS code, e.g., "34" for New Jersey).

To exclude AK/HI/PR for a cleaner continental view:
```javascript
const continental = features.filter(f => !['02','15','72'].includes(f.id));
```

## US Counties (all 3,000+)

```
https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json
```

Each feature has:
- `properties.NAME` — county name
- `properties.STATE` — 2-digit state FIPS (e.g., "34" for NJ, "06" for CA)
- `properties.COUNTY` — 3-digit county FIPS
- `properties.GEO_ID` — combined identifier

To filter for a single state (Python):
```python
import json
with open('us-counties-all.json') as f:
    data = json.load(f)
state_fips = '34'  # NJ. See FIPS table below.
state_counties = [f for f in data['features'] if f['properties']['STATE'] == state_fips]
out = {"type": "FeatureCollection", "features": state_counties}
```

## Common state FIPS codes

| State | FIPS |
|-------|------|
| Alabama | 01 |
| Arizona | 04 |
| California | 06 |
| Colorado | 08 |
| Connecticut | 09 |
| Florida | 12 |
| Georgia | 13 |
| Illinois | 17 |
| Indiana | 18 |
| Maryland | 24 |
| Massachusetts | 25 |
| Michigan | 26 |
| Minnesota | 27 |
| New Jersey | 34 |
| New York | 36 |
| North Carolina | 37 |
| Ohio | 39 |
| Oregon | 41 |
| Pennsylvania | 42 |
| Texas | 48 |
| Virginia | 51 |
| Washington | 53 |

Full list: https://www.census.gov/library/reference/code-lists/ansi.html

## World Countries

```
https://raw.githubusercontent.com/datasets/geo-countries/master/data/countries.geojson
```

## UK regions / European countries / Canadian provinces

- UK regions: https://github.com/martinjc/UK-GeoJSON
- Canada provinces: https://github.com/codeforgermany/click_that_hood/blob/main/public/data/canada.geojson
- Any country subdivision: https://github.com/deldersveld/topojson

## SVG-friendly projection code

The reference implementation includes a simple equirectangular projection that fits any GeoJSON into an SVG viewBox. It handles both `Polygon` and `MultiPolygon` geometries. Copy `project()` and `geomToPath()` from the reference `index.html`.

## Tips

1. **Filter before shipping.** A full US counties GeoJSON is 3.1MB. A single state's counties is 20–30KB. Filter offline, ship the small one.
2. **Simplify for tiny views.** For a card that's 300px wide, you don't need coastline-level detail. Use `mapshaper` (npm) to simplify: `mapshaper input.geojson -simplify 20% -o output.geojson`
3. **Always project on the fly.** Don't hard-code SVG coordinates from Mercator — that locks you into one projection. Compute from `[lon, lat]` in the render function.
