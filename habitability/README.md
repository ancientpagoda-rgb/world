# Human Habitation Atlas

A standalone interactive map at `/habitability/` inside the World project.

## Layers

- **Population density:** WorldPop 1 km population-density ImageServer tiles (2000–2020).
- **Climate zones:** Beck et al. Köppen–Geiger present-climate MapServer tiles, based on 1980–2016 climate normals.
- **Terrain context:** basemap contrast control only; this is not a terrain suitability model.

## Important interpretation

This first version compares observed settlement patterns with broad climate classes. It does **not** yet calculate a validated human-habitability index. Climate suitability is only one part of habitability. A complete model needs additional, independently sourced layers for freshwater availability, heat/cold stress, soil and growing-season potential, elevation/slope, hazards, and infrastructure/access. The map must not treat low population as evidence that a place is naturally uninhabitable.

## Data and attribution

- Population: WorldPop / University of Southampton and CIESIN, Global High Resolution Population Denominators Project, 1 km population-density service. Service metadata: https://worldpop.arcgis.com/arcgis/rest/services/WorldPop_Population_Density_1km/ImageServer
- Climate: Beck, H. E. et al. (2018), *Present and future Köppen–Geiger climate classification maps at 1-km resolution*, Scientific Data 5:180214. CC BY 4.0. https://doi.org/10.1038/sdata.2018.214
- Basemap: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright

## Run locally

Open `index.html` through a local static web server, for example:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/habitability/` from the repository root.
