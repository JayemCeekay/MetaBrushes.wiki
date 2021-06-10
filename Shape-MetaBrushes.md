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

**Example**: `/b stal m1.0 h20 axis smooth`<br>

**Permission**: `metabrushes.stalacmite`<br>

**Description**:<br>
The Stalacmite brush will extrude an area of terrain equal to your brush size from the point you click to a point that is a number of blocks equal to your set height away from the surface of the area. By default, the brush will always extrude blocks upwards vertically along the y-axis. The `flip` parameter will make it extrude blocks downwards instead. By toggling the `axis` parameter, the brush will no longer be locked to the y-axis and will extrude in a direction equal to the surface normal of the point you click. The `smooth` parameter will smooth the outcome of the brush. The `easing` parameter can be used to set the type of easing function you wish to use, which will determine the shape of the brush.

**Argument Explanation**:<br>
`m[decimal]` -- multiplier of smoothing intensity threshold<br>
`h[integer]` -- maximum height of brush<br>
`flip` -- determines brush direction when locked to axis<br>
`axis` -- determines if brush will be locked to axis<br>
`smooth` -- determines whether or not to smooth the brush outcome`<br>
`easing` -- determines shape of brush. Options are `cubic`, `sine`, and `circ`<br>

**Recommended Presets**:<br>
`/b stal axis h25 m0.66 smooth` with a brush size of 12 and a `/v` of stone

***

**MetaRidge Brush:**<br>
/b mr h[integer] m[decimal] b[integer] flip uneven [cubic/sine/circ] smooth axis reset<br>
>Height: h[integer] -- defines the max height of the ridge<br>
>Multiplier: m[decimal] -- defines the multiplier of the smoothing intensity threshold for smooth mode<br>
>Smoothing radius: b[integer] -- defines the radius of the smoothing operation of smooth mode -- KEEP TO A VALUE BELOW 3<br>
>Flip: flip -- a toggle for the direction of the ridge when locked to the y-axis<br>
>Axis: axis -- a toggle to lock or unlock the brush from the y-axis<br>
>Easing: cubic/sine/circ -- a selection for the general shape of the ridge<br>
>Uneven: uneven -- a toggle to randomize the height of each part of the ridge with the defined height as the maximum<br>
>Reset: reset -- clears the current list of ridge path points<br>

>Example presets:<br>
>/b mr h12 axis m1.0 sine b2 uneven with a brush size of 10.<br>

**MetaTerrace Brush:**<br>
/b mt flip tm[decimal] bm[decimal] ts[integer] bs[integer] th[integer] bh[integer] 

> parameter descriptions:<br>
> Intensity Scaling Multiplier: m[decimal] -- Intensity of the blending effect with surrounding terrain.<br>
> Top Steepness Multiplier: tm[decimal] -- Top will have a slope of tm.<br>
> Bottom Steepness Multiplier: bm[decimal] -- Bottom will have a slope of bm.<br>
> Top Max Size: ts[integer] -- Top will start and brush size and go to ts.<br>
> Bottom Max Size: bs[integer] -- Bottom will start at ts and end at bs.<br>
> Top Max Height: th[integer] -- max hieght of top part.<br>
> Bottom Max Height: bh[integer] -- max height of bottom part.<br>
> Direction flip: <flip> -- Controls the direction of up/down for the brush.<br>


**MetaSplines Brush:**<br>
/b ms r[decimal] m[integer] -- _Creates a MetaSpline using the points you set with the arrow, and finalize with gunpowder._

> Example presets:<br>
> /b ms r5 m1.0. This lets you make a nice river bed for plains like areas.