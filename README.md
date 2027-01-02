# DriveonSundayMorning

Pick a drive or ride, for any day, on the best scenic roads in the UK, by car or motorbike.

- **Full drives:** 44 well-known roads, each with a write-up.
- **Short blats:** about 960 local stretches of A and B road, found by measuring the map for bends, hills and open country. Nobody has driven them for this guide.
- **Loops:** about 1,300 routes of 20 to 120 miles that start and finish in the same place, found the same way.

Full drives and loops keep out of towns, meaning built-up areas of 1.5 square kilometres or more. Villages stay in, because they are good places to stop.

Each one shows speed limits, mapped speed cameras, and places to stop for coffee, a drink or a photo. Limits and cameras are incomplete and go out of date, and mobile camera vans aren't included.

**Loop back** on each road works out a way back to the start or home in the browser. It keeps off motorways and goes round towns where it can. **Road map** lays ordinary road mapping over the relief.

**Places** shows towns, villages, cafés, pubs and viewpoints anywhere on the map as you zoom in. Tap one to start from there and see the drives nearby.

**Add your own drive** plans a route on the map. Tap the points to go through and the line follows the roads, using the same network as Loop back. When zoomed in, it also looks up every small lane nearby, live from OpenStreetMap through the public [Overpass API](https://overpass-api.de), so points can go on any road. Saved drives appear under **Mine**, with a height profile, nearby stops, navigation and GPX. They are kept in the browser's local storage (`dsm-mine`), not on a server. **Share** makes a link that carries the drive's points, name and notes.

**Navigate** hands a drive to Google Maps, Waze or Apple Maps. Google Maps takes three stops at a time from a phone, so longer drives go over in parts. Waze takes a single destination, so it only goes to the start.

It is a plain web page with no build step. Open `index.html` through any web server.

| File | What it holds |
| --- | --- |
| `index.html` | The whole app |
| `roads.json` | The full drives |
| `shorts.json` | The short blats |
| `extras.json` | Limits, cameras and stops for the full drives and short blats |
| `loops.json`, `loops/` | The loops, with details split by area |
| `net.json`, `net/` | The road network used by Loop back, split by area |
| `towns.json`, `spots.json`, `spots/` | Places on the map, split by area |
| `postcodes.json` | The middle of each postcode district |
| `relief/`, `tiles/` | Map pictures |

## Data credits

- Roads and place names: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, via [Overture Maps](https://overturemaps.org), under the ODbL. The road, loop, network, places and extras files are derived from it and are available under the same licence.
- Road map overlay: tiles loaded live from OpenStreetMap, © OpenStreetMap contributors.
- Speed cameras: [Campo list](https://github.com/Imisibamiro/campo), 28 December 2026, ODbL, from OpenStreetMap contributors and [MapAtlas](https://mapatlas.eu) (CC BY 4.0).
- Cafés, pubs and sights: Overture Maps places and OpenStreetMap contributors.
- Viewpoint photos: looked up live on [Wikimedia Commons](https://commons.wikimedia.org), credited under each photo. Nothing is copied into this repository.
- Heights: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/), including Environment Agency data © Crown copyright. Looked up live for drives people add.
- Coastline: [Natural Earth](https://www.naturalearthdata.com).
- Postcode districts: [Gibbs/uk-postcodes](https://github.com/Gibbs/uk-postcodes), CC0.
- Map library: [Leaflet](https://leafletjs.com), BSD 2-Clause.
