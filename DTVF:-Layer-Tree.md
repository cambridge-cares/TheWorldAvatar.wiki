
The `tree.json` file allows developers to define the structure that the Layer Tree component will use (letting the user show and hide layers). This file exists as the layer tree stucture does not _have_ to match the structure of the data itself, additional groupings can be added to make the structure clearer to the user. 

When the framework creates a layer for an individual data set, it will name the layer after the data set's `name` field (specified in the `meta.json` file). When a selection in the layer tree is toggles, the layer names within the `layerIDs` array will be shown/hidden; this means that the layer IDs listed here should match the names of the data sets you intend to toggle.

It's also worth noting that when the layer tree is built (which is whenever a leaf data group is selected), if none of the `layerID` entries correspond the layers that have been added to the map (i.e. data sets that are defined in a different group), these entries are skipped and not shown in the tree. This means that you can add entries for every single data set within every single group, but the tree will only show the ones that have been added to the map (i.e the ones in the currently selected group).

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
