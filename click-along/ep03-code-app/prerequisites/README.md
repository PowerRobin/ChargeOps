# Episode 3 — Offline Hamburg map

Complete the [episode 2 checks](../../ep02-dataverse/prompts.md). Enable Code Apps in your development environment and install the [design skill](../../../skills/fluent2-power-platform/).

Extract [hamburg-tiles.zip](hamburg-tiles.zip) into the Code App's `public` directory. Check for `public/tiles/11/1078/659.webp`. Use the app's relative base URL plus `tiles/{z}/{x}/{y}.webp` (XYZ, Web Mercator, 256 px). These are the original locally rendered episode tiles, not downloads from the public OSM tile server.

There are 1,228 images: 25 at zoom 11, 81 at 12 and 1,122 at 14. **Zoom 13 is not included.** Use discrete zoom buttons for 11, 12 and 14, or scale level 12 for 13. Limit navigation to Hamburg (southwest 53.35, 9.64; northeast 53.77, 10.36). Do not fall back to online tiles.

## Attribution

Keep this visible on the map and with redistributed copies:

**© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [Geofabrik Hamburg extract](https://download.geofabrik.de/europe/germany/hamburg.html)**. Source data under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The [raw Hamburg PBF](https://download.geofabrik.de/europe/germany/hamburg-latest.osm.pbf) is a rolling download and may differ from the rendering.

Station markers and observations are separate [Hamburg open data](../../ep02-dataverse/prerequisites/ATTRIBUTION.md), not OSM records.
