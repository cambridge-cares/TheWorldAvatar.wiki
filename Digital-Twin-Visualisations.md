# Introduction

A central framework for Digital Twin Visualisations (the Digital Twin Visualisation Framework, or DTVF) has been created so that in most cases, the process of creating a new visualisation to display pre-generated data is as simple as possible. The goal is that a developer that is inexperienced with Javascript (or the Javascript libraries we're using) can get a reasonable visualisation of the data by simply ensuring the data meets a set format and providing some basic metadata files.

Please note that the DTVF will only automatically detect and plot data that is provided in the accepted format (more on this below), and only produces a basic visualisation. Developers that want to display non-standard data, or create more complex map interactions are free to use the DTVF as a base, but will likely need to handle these additions themselves.

Note that at the time of writing, the DTVF only supports creating visualisations using the [MapBox](https://www.mapbox.com/) library.

# Expected Data Format

The DTVF can detect and plot data automatically provided that the data meets a set structure. Read the [Data Structure](https://github.com/cambridge-cares/TheWorldAvatar/wiki/DTVF:-Data-Structure) page for a breakdown of the supported data structure.

Note that the examples provided in the above page are shortened; an example visualisation that uses the DTVF has been created along with mock data and can be seen in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory.

# Creating a new visualisation

To create a new visualisation using the DTVF, developers first need to ensure that the data they intend to visualise meets the correct format. If it does not, then the developer will not be able to use the framework.

Once the data is in the correct structure, a visualisation can be created by writing a simple `index.html` or `index.php` file that includes then starts the DTVF. This `index` file will also need to include a [MapBox API token](https://docs.mapbox.com/help/getting-started/access-tokens/). This token will be visible by inspecting the source code for your visualisation, so we haven't gone to any lengths to protect it here. If you're a developer using a premium API token, you may want to restrict it's access to certain source domains via the options on the MapBox website.

An example of an `index.html` file is provided in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory; it's recommended that developers use this example to understand the DTVF, then copy and edit it to start their own visualisation.

**Note:** At the time of writing, the JS and CSS files comprising the framework are stored within the example visualisation (in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory). In the future, these files will be separated from the example, hosted remotely (perhaps on the kg.cmclinnovations.com site), then imported as remote resources in any visualisation. Until that happens, developers creating a new visualisation can take a copy of the entire `example-dt-vis` and use that as a base.