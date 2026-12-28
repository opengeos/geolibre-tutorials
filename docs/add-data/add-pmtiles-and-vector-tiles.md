---
description: "Add a PMTiles archive to GeoLibre, draw its vector tiles and color its hexagons by the number of buildings with a graduated style."
image: https://i.ytimg.com/vi/NITKtzuN0L0/maxresdefault.jpg
---

# Add PMTiles and vector tiles

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/NITKtzuN0L0" title="Add PMTiles and vector tiles in GeoLibre" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Add data](index.md) · Lesson 3.8 · 0:54 · 2026-12-24 · [Watch on YouTube](https://youtu.be/NITKtzuN0L0)

Add a PMTiles archive to GeoLibre, draw its vector tiles and color its hexagons by the number of buildings with a graduated style.

## In this video

- The H3 sample counts buildings in hexagons
- Fetch asks which layers the file holds
- Here there is a single layer, called data
- Add Layer draws it on the map, tile by tile
- In Style, pick Graduated: it takes building\_count
- Quantile splits the values into even classes
- Apply style type runs the classification
- Make the outline transparent to see the colors
- Zoom in to see each hexagon and its class

## Links

- Cloud formats: <https://geolibre.app/user-guide/adding-data/#cloud-formats>
- Styling layers: <https://geolibre.app/user-guide/styling/>

## Data and credits

Building counts per H3 cell (PMTiles): <https://data.source.coop/giswqs/opengeos/building_count_h3.pmtiles> (GeoLibre sample data hosted on Source Cooperative).<br>
Basemap: OpenFreeMap (<https://openfreemap.org>), © OpenMapTiles, data © OpenStreetMap contributors (ODbL, <https://www.openstreetmap.org/copyright>).

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
