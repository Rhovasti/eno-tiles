# Eno World Tiles

Custom map tiles generated from satellite imagery of the fantasy world of Eno.

## Overview

This repository contains web map tiles generated from the Eno world satellite basemap using GDAL2Tiles. The tiles are organized in the standard XYZ format and can be used with any web mapping library that supports tile layers.

## Tile Structure

- **Format**: PNG tiles in XYZ structure (`{z}/{x}/{y}.png`)
- **Projection**: Web Mercator (EPSG:3857)
- **Zoom Levels**: 0-8
- **Total Tiles**: 7,390
- **Source**: Eno world satellite imagery (378MB GeoTIFF)

## Usage

### Leaflet.js

```javascript
var enoTiles = L.tileLayer('https://your-username.github.io/eno-tiles/{z}/{x}/{y}.png', {
    attribution: 'Eno World Map',
    minZoom: 0,
    maxZoom: 8,
    tms: false
});

var map = L.map('map', {
    center: [1.37, 10.94],
    zoom: 6,
    layers: [enoTiles]
});
```

### OpenLayers

```javascript
var enoLayer = new ol.layer.Tile({
    source: new ol.source.XYZ({
        url: 'https://your-username.github.io/eno-tiles/{z}/{x}/{y}.png',
        minZoom: 0,
        maxZoom: 8
    })
});
```

## Bounds

The Eno world map covers the following geographic bounds:
- North: 49.319°
- South: -46.578°
- East: -36.595°
- West: 58.479°

## Files

- `leaflet.html` - Example Leaflet implementation
- `openlayers.html` - Example OpenLayers implementation  
- `googlemaps.html` - Example Google Maps implementation
- `tilemapresource.xml` - TileMap service resource descriptor
- `0/` to `8/` - Tile directories organized by zoom level

## Generation

Tiles were generated using GDAL2Tiles from the original Eno satellite imagery:

```bash
gdal2tiles.py --zoom=0-8 satellite.tif eno-tiles/
```

## License

Part of the Eno gaming ecosystem. Custom world tiles for fantasy gaming and worldbuilding.