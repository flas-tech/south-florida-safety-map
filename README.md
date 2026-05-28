# South Florida Safety + Drive-Time Map

An interactive Leaflet.js map covering Fort Lauderdale up to West Palm Beach, showing:

- 🟢 **Safe neighborhoods** (green polygons) — 18 municipalities and sub-neighborhoods considered very safe to live
- 🔴 **High-crime areas to avoid** (red polygons) — 8 zones with elevated crime rates
- 🔵 **FLL Airport drive-time rings** — 15, 30, 45, 60 minute isochrones from Fort Lauderdale–Hollywood International
- 💗 **Wellington drive-time rings** — 15, 30, 45, 60 minute isochrones from Wellington International (Winter Equestrian Festival)

All isochrones are clipped to land (no rings extending into the Atlantic or Everglades).

## Live demo

If GitHub Pages is enabled on this repo, the map is hosted at:

`https://<your-username>.github.io/<repo-name>/`

You can also open `index.html` directly in any modern browser — it's a single self-contained file with the data embedded as inline GeoJSON.

## Features

- **Interactive popups** — click any neighborhood for a description
- **Layer toggles** — show/hide green areas, red areas, FLL rings, or Wellington rings independently
- **Hover tooltips** — see drive-time labels and neighborhood names without clicking
- **Dark CartoDB basemap** — easy on the eyes, good contrast for the colored overlays

## Data sources

- **Boundaries**: [OpenStreetMap](https://www.openstreetmap.org/) via Nominatim (for municipalities) plus approximate rectangles for sub-neighborhoods that lack official OSM polygons (marked with `*` in the original analysis)
- **Drive times**: [OSRM](https://project-osrm.org/) public routing API — free-flow times based on the OSM road network. No live traffic factored in; add ~20% for rush hour
- **Land mask**: [Natural Earth](https://www.naturalearthdata.com/) 10m physical land dataset
- **Safety ratings**: Aggregated from [CrimeGrade](https://crimegrade.org/), [NeighborhoodScout](https://www.neighborhoodscout.com/), and local resident reports

## Caveats

South Florida safety changes block by block. A green-rated city can have isolated rough pockets, and a red-rated city often has safe gated communities. Always verify in person before making housing decisions.

## Tech

- [Leaflet 1.9.4](https://leafletjs.com/) for the interactive map
- [CartoDB Dark Matter](https://carto.com/) tiles for the basemap
- Vanilla HTML/CSS/JS — no build step, no dependencies beyond the Leaflet CDN
