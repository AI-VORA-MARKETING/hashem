# Honor of Kings World Map

An Arabic/English interactive fantasy-world map built with **Leaflet** and a custom simple-coordinate world.

## Features

- Arabic and English place labels.
- Custom world bounds and zoom levels.
- Region polygons, rivers, routes and location markers.
- Responsive controls for zooming and returning to the world view.
- Vector fallback artwork so the map can still render without custom map tiles.

## Run locally

Open `index.html` in a modern browser with an internet connection. The page loads Leaflet from the unpkg CDN.

## Map tiles

The source references a local tile structure at `./tiles/{z}/{x}/{y}.webp`. No tile files are currently included in this repository, so the vector fallback is important for the map's basic presentation.

If custom tiles are added later, place them in the documented folder structure and test all zoom levels.

## Notes

Some place names and locations are fictional or adapted for the world-map concept. This is a fan-made, non-official project and is not affiliated with the Honor of Kings rights holders.

Maintained by **Hashim Atef**.
