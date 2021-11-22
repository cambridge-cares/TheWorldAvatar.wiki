GeoJSON files are used by the [DTVF](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Digital-Twin-Visualisations/) to specify the locations of features and each location's visualisation properties. At the time of writing, it's intended that GeoJSON files only contain the locations of features and their visualisation properties; metadata to be shown to the visualisation viewer should be located within one of the associated `*-meta.json` files.

GeoJSON files for use with the DTVF are expected to follow the standard [GeoJSON format](https://geojson.org/) with a few small additions. Each feature (i.e. location) within a GeoJSON file should have:

* A numerical `id` field that is unique across all features within that file. That `id` field should also be nested within the feature node, but not within the `properties` group (this format is required by some of our mapping library's additional features).
* A `displayName` property. This is the field that the visualisation will use for the user facing name of the location.
* An optional `description` property can also be provided; by default, the `displayName` and `description` field (if present) will be displayed when the user hovers their mouse over a point location.

Each GeoJSON should contain a single type of location (i.e. do not mix Points with Polygons or LineStrings), and will be represented by a single map layer. For more details on the supported location types, see the [Data Structure](https://github.com/cambridge-cares/TheWorldAvatar/wiki/DTVF:-Data-Structure) page.

# Feature Properties
A number of visualisation properties can also be set to style the data. If these properties require more complicated logic is required (e.g. coloring based on some other property), then the visualisation developer will need to handle this outside of the central framework using the data-driven features that MapBox provides. If these properties are omitted, the framework will assign default ones.

MapBox provides a large number of [visualisation properties](https://docs.mapbox.com/mapbox-gl-js/style-spec/layers/), but these cannot be pulled automatically from the GeoJSON file. A key must be agreed upon and used in the GeoJSON's properties, then piped through to the MapBox API upon layer creation. An example of the supported properties is shown below.

**Point properties:**
```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Asset 1",
    "description": "This is a sample description field for Asset 1",
    "circle-radius": 5,
    "circle-color": "#FF0000",
    "circle-opacity": 0.5,
    "circle-stroke-width": 1,
    "circle-stroke-color": "#00FF00",
    "circle-stroke-opacity": 0.5
  },
  "geometry": {
    "type": "Point",
    "coordinates": [0.39516448974609375, 52.76995465467092]
  }
}
```

**Line properties:**
```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Connection 1",
    "description": "This is a sample description field for Connection  1",	
    "line-color": "#FF0000",
    "line-width": 5,
    "line-opacity": 0.33,
  },
  "geometry": {
    "type": "LineString",
    "coordinates": [
      [0.19516448974609375, 51.76995465467092],
      [0.29516448974609375, 52.76995465467092],
      [0.39516448974609375, 53.76995465467092]
    ]
  }
}
```

**Fill properties:**
```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Region 1",
    "description": "This is a sample description field for Region 1",	
    "fill-color": "#FF0000",
    "fill-opacity": 0.33
  },
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
      [0.19516448974609375, 51.76995465467092],
      [0.35516448974609375, 51.96995465467092],
      [0.29516448974609375, 52.16995465467092],
      [0.19516448974609375, 51.76995465467092]
      ]
    ]
  }
}
```


**Fill extrusion properties:**
```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Building 1",
    "description": "This is a sample description field for Building 1",	
    "fill-extrusion-color": "#FF0000",
    "fill-extrusion-opacity": 0.33,
    "fill-extrusion-base": 0,
    "fill-extrusion-height": 25 
  },
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
      [0.19516448974609375, 51.76995465467092],
      [0.35516448974609375, 51.96995465467092],
      [0.29516448974609375, 52.16995465467092],
      [0.19516448974609375, 51.76995465467092]
      ]
    ]
  }
}
```


**Symbol properties:**
```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Symbol 1",
    "description": "This is a sample description field for Symbol 1",	
    "icon-image": "warning",
    "icon-size": 0.75
  },
  "geometry": {
    "type": "Point",
    "coordinates": [
      [0.19516448974609375, 51.76995465467092]
    ]
  }
}
```