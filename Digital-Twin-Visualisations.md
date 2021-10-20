A central framework for Digital Twin Visualisations (the Digital Twin Visualisation Framework, or DTVF) has been created so that in most cases, the process of creating a new visualisation to display pre-generated data is as simple as possible. The goal is that a developer that is inexperienced with Javascript (or the Javascript libraries we're using) can get a reasonable visualisation of the data by simply ensuring the data meets a set format and providing some basic metadata files.

Please note that the DTVF will only automatically detect and plot data that is provided in the accepted format (more on this below), and only produces a basic visualisation. Developers that want to display non-standard data, or create more complex map interactions are free to use the DVTF as a base, but will likely need to handle these additions themselves.

# Expected Data Format

The DTVF can detect and plot data automatically provided that the data meets a set format. This format is detailed below; please note however that, for brevity's sake, concrete examples of these files are not presented here; an example visualisation that uses the DTVF has been created along with mock data and can be see in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) directory.

The DTVF data structure is split into two types of data, Fixed and Additional. 

* **Fixed Data:** This is data that is static, it does not change any of its values for the entire lifecycle of the visualisation. For example, if creating a visualisation of the UK's highest mountains, the locations of these points will likely not change (i.e. is Fixed).

* **Additional Data:** This is data that, whilst still static, is grouped and changes values across said groups. These groupings can be hierarchal and are fully customisable by the visualisation developer. Each of these groups may also have their own GeoJSON file if the group defines a particular sampling/target area or scenario. Using the example above, these groups could represent data from different years, in which the "Number of visitors" or "Rainfall [mm]" values would change depending on which group was selected.

Currently, the DTVF expected a single Fixed Data directory, and zero (or more) Additional Data directories (which can be nested as required). Within each of these directories, sets of data are specified that define locations along with their (optional) metadata and timeseries data. The definition of which files make up each set within a directory, and the name of that set, is specified within the directory's `meta.json` file (more on this later).

An example of the expected data structure is shown below:
```
overall-meta.json
layer-tree.json
/fixed
    - meta.json
    - assets-1.geojson
    - assets-1-meta.json
    - assets-1-timeseries.json

/additional
    - /group-1
          - /sub-group-1
                - boundary.geojson
                - boundary-meta.json
                - assets-1-meta.json
                - assets-1-timeseries.json
          - /sub-group-2
                - boundary.geojson
                - boundary-meta.json
                - assets-1-meta.json
                - assets-1-timeseries.json
    - /group-2
    ...
```

## A note on GeoJSON files

GeoJSON files are expected to follow the standard [GeoJSON format](https://geojson.org/) with a small addition; each feature (i.e. location) within a GeoJSON file should have a numerical "id" field that is unique across all features within that file. That "id" field should also be nested within the feature node, but not within the "properties" group (this format is required by some of our mapping library's additional features).

## A note on Metadata files

Each asset/location/feature may have metadata that is fixed (should be store in the Fixed Data group), or changes value depending on the currently selected group (should be stored in an Additional Data group). It is important to state that any properties listed in the metadata for Additional Data groups, should be new properties and not overwrite default values within the Fixed Data group.

These metadata files should also be split in a similar format to the fixed GeoJSON files they correspond to (i.e. "assets-1.geojson" and "assets-2.geojson" would have separate metadata files). Additionally, for the DTVF to be able to link metadata to the specific asset/location/feature it corresponds to, the same "id" field as mentioned above should be listed in the metadata files.

## A note on Timeseries files

Timeseries files provide data for a particular asset/location/feature that has been measured against Time. These files need to be in a specific format (again utilising the "id" field to link to the feature); to that end, the TimeSeriesClient class within the JPS Base Library should be used to output these files.