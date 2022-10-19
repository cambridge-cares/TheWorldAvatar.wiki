This page details how to set up and configure global parameters and some of the more advanced features offered by the Digital Twin Visualisation Framework (DTVF). These are listed here (rather than in committed README files) as they are likely to pertain to the DTVF as a whole, independent of the selected map provider.

Each of these features/configuration options should be specified within a `settings.json` file within the hosted directory of the visualisation (i.e. next to the `index.html` file). The file should be a standard JSON object with one (or more) of the following fields.

# Map Position

The default position of the map can be specified via the `start` field of the settings file. The specific fields within this node differ depending on the map provider; an example for each is detailed below.

## Mapbox

The following snippet specifies the starting location of the map within Mapbox.

```json
"start": {
    "center": [60, 37],
    "zoom": 2,
    "bearing": 0,
    "pitch": 45
}
``` 

## Cesium

The following snippet specifies the starting location of the camera within CesiumJS. Note that this is the position of the camera itself, not what it is looking at.

```json
"start": {
    "center": [7.621435, 49.180285, 50],
    "heading": 90,
    "pitch": -45,
    "roll": 0.0
}
``` 


# Map Imagery

# Feature Fields

# Feature Searching

_TODO_