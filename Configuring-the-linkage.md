Underworld and Badlands model the world in different terms. You need to provide information that helps the linkage how to translate between the two worldviews.

## Spatial representations of the domain

Underworld models the domain in terms of fixed volumes, which it calls 'elements'. (Comp sci people might like 'voxels'.) Any imaginable 3D structure can be modelled in this way. As the domain changes, the volume boundaries usually stay fixed, but the material types/densities/other parameters change.

Badlands models the domain as a 2.5D mesh (X and Y along the 'ground' and variable Z for elevation). As the domain changes, the elevation changes to reflect the movement of sediment. The X and Y coordinates of nodes can also change to reflect tectonic movement - which is what Underworld models.

What this means for the modeller is that:

* You need to make sure the initial state of the two models is similar. Linkage will write out the initial state before the model runs so you can make sure both Underworld and Badlands see the world equivalently. The initial Badlands state (whether intialised flat or from a DEM) will clip the Underworld volumes.
* You need to make sure both models have equivalent worldviews as the model progresses in time. 

## Material types

Underworld lets you assign arbitrary material types to elements.

Badlands has two predefined material types: air and sediment.

You need to tell the linkage which Underworld material types correspond to which Badlands material types (```air_material_indices``` and ```sediment_material_indices```). Further, when Badlands erodes or deposits material, you need to tell the linkage which Underworld material types to use (```deposited_material_index``` and ```eroded_material_index```).

## Loading DEMs

If you load a DEM to set the initial surface, think about what material type you want to use. 

* If Underworld has an air-like material under the new DEM surface, that air will be converted to sediment.
* If Underworld has a sediment-like material under the new DEM surface, the material above the DEM will be converted to air.
