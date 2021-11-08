MapBox supports the `symbol` layer type which allows point locations to be represented by pre-registered bitmap icons (unfortunately vector icons are not currently supported).

Note that the `symbol` layer type is distinct from the `circle` one, this means that all locations within a `symbol` layer must have a corresponding icon (i.e. you cannot mix circles and symbols). A potential workaround (if needed), is to generate icons that are colored circles and load those as symbols.

## Loading images

Before symbol icons can be plotted on the map, each icon must be loaded with a unique name. The `IconHandler` class of the framework provides a `registerIcon(url)` method to load an icon from an absolute URL; this will make the icon available for use on the map using its file name (minus extension). Note that due to internal MapBox quirks, all icons must be re-loaded after a terrain change (an example of this is shown in the [example-dt-vis](https://github.com/cambridge-cares/TheWorldAvatar/tree/dev-combined-vis/web/UKDigitalTwin/example-dt-vis) implementation).

Once an symbol icon has been loaded, the `icon-image` GeoJSON propery can be used to decide which icon is used to represent the point.