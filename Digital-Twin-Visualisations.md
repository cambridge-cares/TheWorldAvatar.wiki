A central framework for Digital Twin Visualisations (the Digital Twin Visualisation Framework, or DTVF) has been created so that in most cases, the process of creating a new visualisation to display pre-generated data is as simple as possible. The goal is that a developer that is inexperienced with Javascript (or the Javascript libraries we're using) can get a reasonable visualisation of the data by simply ensuring the data meets a set format and providing some basic metadata files.

Please note that the DTVF will only automatically detect and plot data that is provided in the accepted format (more on this below), and only produces a basic visualisation. Developers that want to display non-standard data, or create more complex map interactions are free to use the DVTF as a base, but will likely need to handle these additions themselves.

# Expected Data Format

The DTVF can detect and plot data automatically provided that the data meets a set format. This format is detailed below; please note however that, for brevity's sake, concrete examples of these files are not presented here; an example visualisation that uses the DTVF has been created along with mock data and can be see in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory.

The DTVF data structure is split into two types of data, Fixed and Additional. 

* **Fixed Data:** This is data that is static, it does not change any of its values for the entire lifecycle of the visualisation. For example, if creating a visualisation of the UK's highest mountains, the locations of these points will likely not change (i.e. is Fixed).

* **Additional Data:** This is data that, whilst still static, is grouped and changes values across said groups. These groupings can be hierarchal and are fully customisable by the visualisation developer. Using the example above, these groups could represent data from different years, in which the "Number of visitors" or "Rainfall [mm]" values would change depending on which group was selected.

Currently, the DTVF expected a single Fixed Data directory, and zero (or more) Additional Data directories (which can be nested as required). Within each of these directories, sets of data are specified that define locations along with their (optional) metadata and timeseries data. 