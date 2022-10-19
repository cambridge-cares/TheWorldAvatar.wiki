This page details how to set up and configure global parameters and some of the more advanced features offered by the Digital Twin Visualisation Framework (DTVF). These are listed here (rather than in committed README files) as they are likely to pertain to the DTVF as a whole, independent of the selected map provider.

Each of these features/configuration options should be specified within a `settings.json` file within the hosted directory of the visualisation (i.e. next to the `index.html` file). The file should be a standard JSON object with one (or more) of the following fields.

# Map Position

The default position of the map can be specified via the `start` field of the settings file. The specific fields within this node differ depending on the map provider; an example for each is detailed below.

<table width="100%">
    <tr>
        <td width="50%">
            <pre>
                ```json
"start": {
    "center": [7.621435, 49.180285, 50],
    "heading": 90,
    "pitch": -45,
    "roll": 0.0
}
``` 
            </pre>
        </td>
        <td width="50%"></td>
    <tr>
</table>

# Map Imagery

# Feature Fields

# Feature Searching

_TODO_