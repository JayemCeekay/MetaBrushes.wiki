## MetaBalls Brush:<br>

**Command Syntax**: `/b mb m[Intensity Threshold Multiplier]`<br>

**Example**: `/b mb m0.85`<br>

**Permission**: `metabrushes.metaballs`<br>

**Description**:<br>
The MetaBalls brush Places a metaball at the location you click that will blend into the surrounding area. Intensity threshold values higher than 1.0 makes the brush less intense, while lower values increase the overall intensity
**Recommended Presets**:<br>
`/b mb m1.0` with a brush size of `/b` of 8 - 12.

***

## MetaVoxels Brush:<br>

**Command Syntax**: `/b mvx m[Intensity Threshold Multiplier]`<br>

**Example**: `/b mvx m1.0`<br>

**Permission**: `metabrushes.metavoxels`<br>

**Description**:<br>
The MetaVoxels brush functions in the same way as the MetaBalls brush, but in the shape of a cube instead of a sphere.

***

## MetaCylinders Brush:<br>

**Command Syntax**: `/b mc m[Intensity Threshold Multiplier] [flip]`<br>

**Example**: `/b mc m1.0` while using `/vh 12`<br>

**Permission**: `metabrushes.metacylinders`<br>

**Description**:<br>
The MetaCylinders brush places a cylinder of discs going upwards with a height equal to your voxelheight `/vh` that will attempt to blend into existing material. The flip parameter will make the brush start from where you click and go down instead of up. The gunpowder will remove material.

**Recommended Presets**:<br>
`/b mc m1.0 flip` with a `/vh` of 5 and `/b` of 8.

***

## Stalacmite Brush:<br>

**Command Syntax**: `/b stal m[Intensity Threshold Multiplier] h[height] [flip] [axis] [smooth] [easing]`<br>

**Example**: `/b stal m1.0 h20 axis smooth sine`<br>

**Permission**: `metabrushes.stalacmite`<br>

**Description**:<br>
The Stalacmite brush will extrude an area of terrain equal to your brush size from the point you click to a point that is a number of blocks equal to your set height away from the surface of the area. By default, the brush will always extrude blocks upwards vertically along the y-axis. The `flip` parameter will make it extrude blocks downwards instead. By toggling the `axis` parameter, the brush will no longer be locked to the y-axis and will extrude in a direction equal to the surface normal of the point you click. The `smooth` parameter will smooth the outcome of the brush. The `easing` parameter can be used to set the type of easing function you wish to use, which will determine the shape of the brush.

**Argument Explanation**:<br>
`m[decimal]` -- multiplier of smoothing intensity threshold<br>
`h[integer]` -- maximum height of brush<br>
`flip` -- determines brush direction when locked to axis<br>
`axis` -- determines if brush will be locked to axis<br>
`smooth` -- determines whether or not to smooth the brush outcome<br>
`easing` -- determines shape of brush. Options are `cubic`, `sine`, and `circ`<br>

**Recommended Presets**:<br>
`/b stal axis h25 m0.66 smooth` with a brush size of 12 and a `/v` of stone

***

## MetaRidge Brush:<br>

**Command Syntax**: `/b mr m[intensity threshold multiplier] h[height] [flip] [uneven] [easing] [smooth] [axis] [reset]`<br>

**Example**: `/b mr m1.0 h20 uneven sine smooth`<br>

**Permission**: `metabrushes.metaridge`<br>

**Description**:<br>
The MetaRidge brush functions just like the Stalacmite brush, except it is done along a path set via a series of points using the arrow. Once a set of points has been created, the gunpowder can be used to generate the metaridge. The `uneven` parameter will make it so each section of the generated ridge has a randomized height. The `reset` parameter will clear all points set when used.

**Argument Explanation**:<br>
`h[integer]` -- defines the max height of the ridge<br>
`m[decimal]` -- defines the multiplier of the smoothing intensity threshold for smooth mode<br>
`flip` -- a toggle for the direction of the ridge when locked to the y-axis<br>
`axis` -- a toggle to lock or unlock the brush from the y-axis<br>
`easing` -- a selection for the general shape of the ridge<br>
`uneven` -- a toggle to randomize the height of each part of the ridge with the defined height as the maximum<br>
`reset` -- clears the current list of ridge path points<br>

**Recommended Presets**:<br>
`/b mr h12 axis m1.0 sine uneven` with a brush size of 10.<br>

***

## MetaTerrace Brush:<br>

**Command Syntax**: `/b mt m[intensity threshold multiplier] tm[top angle multiplier] bm[bottom angle multiplier] ts[top max size] bs[bottom max size] th[top height] bh[bottom height] flip`

**Example**: `/b mt m1.0 tm0 bm0 ts18 bs26 th5 bh12`<br>

**Permission**: `metabrushes.metaterrace`<br>

**Description**:<br>
The MetaTerrace brush will create a terrace-like shape that consists of 2 parts, a top and a bottom. The parameters for both parts can be changed to determine the shape of the brush. The `flip` parameter will reverse the direction of the brush.

**Argument Explanation**:<br>
`m[decimal]` -- Intensity of the blending effect with surrounding terrain.<br>
`tm[decimal]` -- Top will have a slope of tm.<br>
`bm[decimal]` -- Bottom will have a slope of bm.<br>
`ts[integer]` -- Top will start and brush size and go to ts.<br>
`bs[integer]` -- Bottom will start at ts and end at bs.<br>
`th[integer]` -- max hieght of top part.<br>
`bh[integer]` -- max height of bottom part.<br>
`flip` -- Controls the direction of up/down for the brush.<br>

***

## MetaSplines Brush:<br>

**Command Syntax**: `/b ms r[radius] m[Intensity Threshold Multiplier]`<br>

**Example**: `/b ms r5 m1.0`<br>

**Permission**: `metabrushes.metasplines`<br>

**Description**:<br>
The MetaSplines brush will create a spline based off the points you set using arrow. Using gunpowder will make it generate the spline. It will attempt to blend into the existing area.

**Recommended Presets**:<br>
`/b ms r5 m1.0` with a `/v air` -- This lets you make a nice river bed for plains like areas.