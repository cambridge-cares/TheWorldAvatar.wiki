GeoJSON files are used by the [DTVF](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Digital-Twin-Visualisations/) to specify the locations of features and their visualisation properties. At the time of writing, it's intended that GeoJSON files only contain the locations of features and their visualisation properties; metadata to be shown to the visualisation viewer should be located within one of the associated `*-meta.json` files.

GeoJSON files for use with the  are expected to follow the standard [GeoJSON format](https://geojson.org/) with a few small additions. Each feature (i.e. location) within a GeoJSON file should have:

* A numerical `id` field that is unique across all features within that file. That `id` field should also be nested within the feature node, but not within the `properties` group (this format is required by some of our mapping library's additional features).
* A `displayName` property. This is the field that the visualisation will use for the user facing name of the location.
* An optional `description` property can also be provided; by default, the `displayName` and `description` field (if present) will be displayed when the user hovers their mouse over a point location.

A number of visualisation properties are also required to style the data. Note that it is currently the responsibility of the GeoJSON producer to add visualisation properties to their data, the DTVF will not attempt to automatically style the data set if the properties are missing. If these properties cannot be added to the GeoJSON, or more complicated logic is required (e.g. coloring based on some other property), then the visualisation developer will need to handle this outside of the central framework.

MapBox provides a large number of [visualisation properties](https://docs.mapbox.com/mapbox-gl-js/style-spec/layers/), but these cannot be pulled dynamically from the GeoJSON file. A key must be agreed upon and used in the GeoJSON's properties, then piped through to the MapBox API upon layer creation.

At the time of writing, supported visualisation properties only apply to Point and Polygon features and are used to create Circles and Fills respectively. An example of the supported properties is shown below.

```json
{
  "type": "Feature",
  "id": 1,
  "properties": {
    "displayName": "Asset 1",
    "description": "This is a sample description field for Asset 1",
    "circle-radius": "5",
    "circle-color": "#FF0000",
    "circle-stroke-width": "1",
    "circle-stroke-color": "#00FF00",
    "circle-opacity": "0.5"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [0.39516448974609375, 52.76995465467092]
  }
},
{
  "type": "Feature",
  "id": 2,
  "properties": {
    "displayName": "Region 1",
    "description": "This is a sample description field for Region 1",	
    "fill-color": "#FF0000",
    "fill-outline-color": "#00FF00",
    "fill-opacity": "0.5",
  },
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [0.19516448974609375, 51.76995465467092],
      [0.29516448974609375, 52.76995465467092],
      [0.39516448974609375, 53.76995465467092]
    ]
  }
},
```
