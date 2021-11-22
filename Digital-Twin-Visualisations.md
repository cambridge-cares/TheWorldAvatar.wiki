# Introduction

A central framework for Digital Twin Visualisations (the Digital Twin Visualisation Framework, or DTVF) has been created so that in most cases, the process of creating a new visualisation to display pre-generated data is as simple as possible. The goal is that a developer that is inexperienced with Javascript (or the Javascript libraries we're using) can get a reasonable visualisation of the data by simply ensuring the data meets a set format and providing some basic metadata files.

Please note that the DTVF will only automatically detect and plot data that is provided in the accepted format (more on this below), and only produces a basic visualisation. Developers that want to display non-standard data, or create more complex map interactions are free to use the DTVF as a base, but will likely need to handle these additions themselves.

# Expected Data Format

The DTVF can detect and plot data automatically provided that the data meets a set structure. Read the [Data Structure](https://github.com/cambridge-cares/TheWorldAvatar/wiki/DTVF:-Data-Structure) page for a breakdown of the supported data structure.

Note that the examples provided in the above page are shortened; an example visualisation that uses the DTVF has been created along with mock data and can be seen in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory.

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