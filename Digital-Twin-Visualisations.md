A central framework for Digital Twin Visualisations (the Digital Twin Visualisation Framework, or DTVF) has been created so that in most cases, the process of creating a new visualisation to display pre-generated data is as simple as possible. The goal is that a developer that is inexperienced with Javascript (or the Javascript libraries we're using) can get a reasonable visualisation of the data by simply ensuring the data meets a set format and providing some basic metadata files.

Please note that the DTVF will only automatically detect and plot data that is provided in the accepted format (more on this below), and only produces a basic visualisation. Developers that want to display non-standard data, or create more complex map interactions are free to use the DTVF as a base, but will likely need to handle these additions themselves.

# Expected Data Format

The DTVF can detect and plot data automatically provided that the data meets a set format. This format is detailed below; please note however that, for brevity's sake, the examples provided here are shortened; an example visualisation that uses the DTVF has been created along with mock data and can be seen in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory.

The DTVF data structure is split into two types of data, Fixed and Additional. 

* **Fixed Data:** This is data that is static, it does not change any of its values for the entire lifecycle of the visualisation. For example, if creating a visualisation of the UK's highest mountains, the locations of these points will likely not change (i.e. is Fixed).

* **Additional Data:** This is data that, whilst still static, is grouped and changes values across said groups. These groupings can be hierarchal and are fully customisable by the visualisation developer. Each of these groups may also have their own GeoJSON file if the group defines a particular sampling/target area or scenario. Using the example above, these groups could represent data from different years, in which the "Number of visitors" or "Rainfall [mm]" values would change depending on which group was selected.

Currently, the DTVF expects a single Fixed Data directory, and zero (or more) Additional Data directories (which can be nested as required). Within each of these directories, sets of data are specified that define locations along with their (optional) metadata and timeseries data. The definition of which directories are groups, and which files make up each set within a directory, are specified in the `meta.json` files (more on this later).

An example of the expected data structure is shown below:
```
- overall-meta.json
- layer-tree.json
- fixed/
    - meta.json
    - assets-1.geojson
    - assets-1-meta.json
    - assets-1-timeseries.json

- additional/
    - meta.json
    - group-1/
          - meta.json
          - sub-group-1/
                - meta.json
                - boundary.geojson
                - boundary-meta.json
                - assets-1-meta.json
                - assets-1-timeseries.json
          - sub-group-2/
                - meta.json
                - boundary.geojson
                - boundary-meta.json
                - assets-1-meta.json
                - assets-1-timeseries.json
    - group-2/
    ...
```

The `overall-meta.json` file lists details that affect the entirety of the visualisation, include the API key for the MapBox mapping library, and the default position/zoom of the map.

```json
{
    "name": "Example Visualisation",
    "description": "Some descriptive text would go here.",
    "apiKey": "MAPBOX-API-KEY",
    "defaultCenter": [0.3976, 52.7543],
    "defaultZoom": 8,
    "fixedDirectory": "fixed",
    "additionalDirectory": "additional"
}
```

The `layer-tree.json` file allows developers to define the structure that the layer tree component will use (letting the user show and hide layers). This file exists as the layer tree stucture does not have to match the structure of the data itself, groupings can be added to make the structure clearer to the user. Note that this file defines a user facing layer name (i.e. the one in the tree) and links it to one (or more) MapBox layers IDs. The IDs of the MapBox layer are pulled from the name of the data sets listed in the `meta.json` files.

It's also worth noting that when the layer tree is built, any entry that does not have any MapBox layers that are actually present on the map (even if hidden), will be skipped. This means that you can add entries for every single Additional Data group, but the tree will only show the ones that have been added to the map. Note that at the time of writing, the tree logic is not clever enough to automatically remove groups entries that contain no visible layers.

Developers can also specify if multiple layers within a group can be shown at the same time; changing the `controlType` field (which is `checkbox` if not present) to `radio` will use radiobutton controls so that only a single layer within that group can be active at once.

```json
[
    {
        "groupName": "All Assets",
        "layers": [               
            {
                "layerName": "Assets #1",
                "defaultState": "visible",
                "layerIDs": ["assets-1"]
            },
            {
                "layerName": "Assets #2",
                "defaultState": "visible",
                "layerIDs": ["assets-2"]
            }
        ]
    },
    {
        "groupName": "Sampling Areas",
        "controlType": "checkbox",
        "layers": [
            {
                "layerName": "Sampling Area 1",
                "defaultState": "visible",
                "layerIDs":  ["sampling-area-1"]
            },
            {
                "layerName": "Sampling Area 2",
                "defaultState": "visible",
                "layerIDs":  ["sampling-area-2"]
            }
        ]
    }
]
```

The `meta.json` files within each directory simply describe the locations of subdirectories, or if in a leaf directory, definitions of each data set. Note that the "name" field in this meta file is the name that is used for the MapBox source and layer IDs when added to the map (this will matter when writing the `layer-tree.json` file).

```json
{
    "dataSets": [
        {
            "name": "boundary",
            "locationFile": "boundary.geojson",
            "locationType": "polygon",
            "metaFiles": ["boundary-meta.json"]
        },
        {
            "name": "assets-1",
            "metaFiles": ["assets-1-meta.json"],
            "timeseriesFiles": ["assets-1-timeseries.json"]
        },
        {
            "name": "assets-2",
            "metaFiles": ["assets-2-meta.json"],
            "timeseriesFiles": ["assets-2-timeseries.json"]
        }
    ]
}
```

## A note on GeoJSON files.

GeoJSON files are used to provide the framework with the locations of the feature you wish to plot. For full compatability with the framework, a number of factors should be considered when producing GeoJSON files. For more information, read the [GeoJSON](https://github.com/cambridge-cares/TheWorldAvatar/wiki/GeoJSON) page.

## A note on Metadata files

Each asset/location/feature may have metadata that is fixed (should be store in the Fixed Data group), or changes value depending on the currently selected group (should be stored in an Additional Data group). It is important to state that any properties listed in the metadata for Additional Data groups, should be new properties and not overwrite default values within the Fixed Data group.

These metadata files should also be split in a similar format to the fixed GeoJSON files they correspond to (i.e. `assets-1.geojson` and `assets-2.geojson` would have separate metadata files). Additionally, for the DTVF to be able to link metadata to the specific asset/location/feature it corresponds to, the same `id` field as mentioned above should be listed in the metadata files.

## A note on Timeseries files

Timeseries files provide data for a particular asset/location/feature that has been measured against Time. These files need to be in a specific format (again utilising the `id` field to link to the feature); to that end, the TimeSeriesClient class within the JPS Base Library should be used to output these files.

# Creating a new visualisation

To create a new visualisation using the DTVF, developers first need to ensure that the data they intend to visualise meets the above format. If it does not, then the developer will not be able to use the framework.

Once the data is in the correct format, a visualisation can be created by writing a simple `index.html` or `index.php` file that includes then starts the DTVF. An example of this is provided in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory; it's recommended that developers use this example to understand the DTVF, then copy and edit it to start their own visualisation.

**Note:** At the time of writing, the JS and CSS files comprising the framework are stored within the example visualisation (in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory). In the future, these files will be separated from the example, hosted remotely (perhaps on the kg.cmclinnovations.com site), then imported as remote resources in any visualisation. Until that happens, developers creating a new visualisation can take a copy of the entire `example-dt-vis` and use that as a base.

**This page is under development, more details will be added soon.**