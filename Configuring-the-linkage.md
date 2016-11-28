Underworld and Badlands model the world in different terms. You need to provide information that helps the linkage how to translate between the two worldviews.

## Material types

Underworld lets you assign arbitrary material types to elements.

Badlands has two predefined material types: air and sediment.

You need to tell the linkage which Underworld material types correspond to which Badlands material types (```air_material_indices``` and ```sediment_material_indices```). Further, when Badlands erodes or deposits material, you need to tell the linkage which Underworld material types to use (```deposited_material_index``` and ```eroded_material_index```).

* TODO