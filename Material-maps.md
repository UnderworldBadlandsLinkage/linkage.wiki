You need to tell the linkage how Underworld materials correspond to Badlands layers. To do this, you define the `material_map` in the linkage object.

Most Badlands models will only use two layers: air and sediment. The default `material_map` looks like:

    material_map = [
        [0],  # air layer
        [1],  # sediment layer
    ]

Using this map, air is mapped to Underworld material index 0, and sediment is mapped to Underworld material index 1. 

You can specify multiple Underworld material indices to map to a Badlands layer. For example, if you had 'heavy' material as index 2 and 'light' material as index 3, you might write:

    material_map = [
        [0],  # air layer
        [2, 3]  # sediment layer
    ]

Both 'heavy' and 'light' materials would be mapped to Badlands' default sediment layer. The first entry in the list corresponds to the air layer. The second entry corresponds to the sediment layer. 

## Erosion and deposition

Badlands will erode and deposit material. When it erodes, it replaces material with air, and when it deposits, it replaces material with sediment. 

**The first Underworld material in the air or sediment entry is the one that gets used when Badlands changes a material.**

So for the following example:

    material_map = [
        [0],  # air layer
        [2, 3]  # sediment layer
    ]

When Badlands erodes material, that becomes material index 0 in Underworld. When Badlands *deposits* material, that becomes material index 2 in Underworld, because 2 is the first entry in the mapping.

You might want to explicitly track where material has been eroded or deposited, in which case you could define new material types that are not used in the initial state of your model. Say you've build a model with three Underworld materials: air (index 0), 'light' (index 2) and 'heavy' (index 3). You want to know where material has been added or removed, so you define an 'eroded' material (index 101) and a 'deposited' material (index 102). Then, you could define the material map like so:

    material_map = [
        [101, 0],  # air layer
        [102, 2, 3]  # sediment layer
    ]

## Erodibility layers

Badlands allows multiple layers of material with different erodibility characteristics. The `material_map` needs extra entries to accomodate this. The rule is:

**The first entry defines the Badlands air layer. The entry at index *n* corresponds to Badlands erodibility layer *n*.**

For example, say you have a three-layer-plus-air Badlands model. You would then define your `material_map` like so:

    material_map = [
        [0],  # air layer
        [10],  # top layer; uses Underworld material index 10
        [11],  # middle layer; uses Underworld material index 11
        [12],  # bottom layer; uses Underworld material index 12
    ]
