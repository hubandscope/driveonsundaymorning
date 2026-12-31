# DriveonSundayMorning

Pick a Sunday morning drive or ride on the best scenic roads in the UK, by car or motorbike.

- **Full drives:** 43 well-known roads, each with a write-up.
- **Short blats:** about 960 local stretches of A and B road, found by measuring the map for bends, hills and open country. Nobody has driven them for this guide.

It is a plain web page with no build step. Open `index.html` through any web server.

| File | What it holds |
| --- | --- |
| `index.html` | The whole app |
| `roads.json` | The full drives |
| `shorts.json` | The short blats |
| `postcodes.json` | The middle of each postcode district |
| `relief/`, `tiles/` | Map pictures |

## Data credits

- Roads and place names: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, via [Overture Maps](https://overturemaps.org), under the ODbL. `roads.json` and `shorts.json` are derived from it and are available under the same licence.
- Heights: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/), including Environment Agency data © Crown copyright.
- Coastline: [Natural Earth](https://www.naturalearthdata.com).
- Postcode districts: [Gibbs/uk-postcodes](https://github.com/Gibbs/uk-postcodes), CC0.
- Map library: [Leaflet](https://leafletjs.com), BSD 2-Clause.
