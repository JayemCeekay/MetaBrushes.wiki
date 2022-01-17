# List of Brushes
Brushes in FastAsyncVoxelSniper and most versions of VoxelSniper are generally broken up into 2 primary categories, Regular Brushes or Performer Brushes.
A Regular Brush is one that does not accept performers such as VoxelSniper's Erode, HeatRay, or Dome brushes.
A Performer Brush is one that uses performers that can be changed to alter the operation of the brush, such as Ball, Overlay, or FillDown brushes.
MetaBrushes adds a 3rd category called MetaBrushes, which are an extension of performer brushes, but utilize an additional algorithm performed at the end of each brush to either smooth the output or adapt it to nearby blocks.

Each brush that is categorized as the type MetaBrush will make use of these parameters in some way. The defaults for each and their descriptions are shown below:
* **intensity[decimal]** - determines the resulting intensity of the adaptation and smoothing algorithm. Default is 100.0.
* **metaRadius[integer]** - defines the additional radius for determining the blocks affected by the adaptation and smoothing algorithm. Default is 2.
* **gridMultiplier[decimal]** - defines the multiplier used for spacing out the grid points used for the adaptation and smoothing algorithm. Default is 1.0.
* **adapt** - Toggles whether or not to adapt the brush to nearby blocks. Default is enabled.
* **smooth** - Toggles whether or not to smooth the brush. Default is disabled.
* **distance** - Toggles whether or not to use a distance-based algorithm for the adaptation section. Default is enabled.

Each brush will also contain its own default MetaBrush settings if they are different from what is shown above.

Another thing that should be noted is that the style of parameters use in MetaBrushes differs from that of the usual VoxelSniper or FastAsyncVoxelSniper parameters for brushes. In MetaBrushes, there are generally 2 types of parameters, a value accepting parameter, and a toggle parameter. Value accepting prameters will be shown in parameter suggestions having an open bracket at the end of the parameter name, such as `intensity[`, and accept a value followed by a closing bracket. An example would be `intensity[100.0]`. A toggle parameter will simply be the parameter name by itself, such as `smooth`, repeated use of which will toggle the setting it handles between enabled and disabled.

## MetaBalls Brush<br>

***Type: MetaBrush***<br>

**Command Syntax**: `/b mb [MetaBrush Parameters]`<br>

**Example**: `/b mb`<br>

**Default MetaBrush Parameters**:<br>
* gridMultiplier[0.75]
* distance = true
<br>

**Permission**: `metabrushes.metaballs`<br>

**Description**:<br>
The MetaBalls brush Places a metaball at the location you click that will adapt to the surrounding area. Intensity values higher than 100.0 makes the brush place more material, while lower values will reduce the amount of material placed.
**Recommended Presets**:<br>
`/b mb` with a brush size of `/b` of 12 - 18.

***

## MetaVoxels Brush<br>

***Type: MetaBrush***<br>

**Command Syntax**: `/b mvx [MetaBrush Parameters]`<br>

**Example**: `/b mvx`<br>

**Permission**: `metabrushes.metavoxels`<br>

**Description**:<br>
The MetaVoxels brush functions in the same way as the MetaBalls brush, but in the shape of a cube instead of a sphere.

***

## MetaCylinders Brush<br>

**Command Syntax**: `/b mc m[Intensity Threshold Multiplier] [flip]`<br>

**Example**: `/b mc m1.0` while using `/vh 12`<br>

**Permission**: `metabrushes.metacylinders`<br>

**Description**:<br>
The MetaCylinders brush places a cylinder of discs going upwards with a height equal to your voxelheight `/vh` that will attempt to blend into existing material. The flip parameter will make the brush start from where you click and go down instead of up. The gunpowder will remove material.

**Recommended Presets**:<br>
`/b mc m1.0 flip` with a `/vh` of 5 and `/b` of 8.

***

## Stalacmite Brush<br>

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

## MetaRidge Brush<br>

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

## MetaSplines Brush<br>

**Command Syntax**: `/b ms r[radius] m[Intensity Threshold Multiplier]`<br>

**Example**: `/b ms r5 m1.0`<br>

**Permission**: `metabrushes.metasplines`<br>

**Description**:<br>
The MetaSplines brush will create a spline based off the points you set using arrow. Using gunpowder will make it generate the spline. It will attempt to blend into the existing area.

**Recommended Presets**:<br>
`/b ms r5 m1.0` with a `/v air` -- This lets you make a nice river bed for plains like areas.

***
## Hydrosion Brush<br>

**Command Syntax**: `/b hydro droplets[integer] radius[decimal] lifetime[integer] threshold[decimal]`<br>

**Example**: `/b hydro droplets[10] radius[3] lifetime[150] threshold[1.0]`<br>

**Permission**: `metabrushes.hydrosion`<br>

**Description**:<br>
Simulates hydraulic erosion starting from a number of points set by `droplets` that last a `lifetime` rolling down the landscape. The intensity of the erosion is based off the `threshold` multiplier and the `radius` of the erosion. Your brush size will determine the area droplets can begin in. Leaving the `threshold` value at 0.0 will make erosion automatically adjust based off sediment collected.

**Recommended Presets**:<br>
`/b hydro droplets[10] lifetime[100] radius[2]` with `/b 10` and `/v (material)` such as wool. After using arrow a few times to set some paths, replace wool with air.<br>
`/b hydro droplets[1] lifetime[100] radius[2]` with `/b of 0` - This lets you set a single path beginning exactly where you click.<br>
`/b hydro droplets[1] lifetime[50] radius[10]` with `/b of 0` - This lets you get a rather short and wide path. (may be slower to execute)<br>

Click below to go to the video! !VIDEO OUTDATED!<br>

[![MetaBrushes Hydrosion Example](https://i.imgur.com/aKFCfKy.png?1)](https://youtu.be/7jJyUHGWpSY "MetaBrushes Hydrosion Example")

***

## Airosion Brush<br>

**Command Syntax**: `/b wind streams[integer] lifetime[integer] radius[decimal] threshold[decimal]`<br>

**Example**: `/b wind streams[20] lifetime[150] radius[3] threshold[0.5]`<br>

**Permission**: `metabrushes.airosion`<br>

**Description**:<br>
The Airosion brush will launch wind streams starting from an area of your brush size centered on your position towards the direction you are looking that will tear away the surfaces it comes in contact with as it travels. The streams will conform to and follow the shape of the surfaces it meets, and only tear away the surface blocks of a radius you define from the center of the stream. New streams are generated on each brush operation. In the future, gunpowder will allow you to repeat the latest streams generated with each use. The brush is similar to Hydrosion brush in that each stream has a specified lifetime. Improvements will be made in future updates.

**Argument Explanation**:<br>

`/b wind streams[integer] lifetime[integer] radius[decimal] threshold[decimal]`<br>
`streams[integer] -- defines the number of wind streams to generate`<br>
`radius[decimal] -- defines how wide the wind stream should be which determines how much of the surface it erodes`<br>
`lifetime[integer] -- defines the lifetime of the wind streams generated`<br>
`threshold[decimal] -- defines the intensity of the erosion based off a multiplier`<br>

**Recommended presets:**<br>
`/b wind streams[30] radius[3] lifetime[150]` with `/b 30` and `/v air`, click a few times in the same direction while hovering a bit away from the area. Then smooth the area with a smoothing tool such as MetaBlend brush, `/b mbb`, or MetaErode brush smooth preset `/b me smooth`. <br>

***

## MetaErodeBlend Brush<br>

**Command Syntax**:<br>`/b meb [preset]`<br>or<br>`/b meb erosionFaces[integer] fillFaces[integer] erosionRecursions[integer] fillRecursions[integer] water`<br>

**Example**: `/b meb erosionFaces[3] fillFaces[3] erosionRecrusions[1] fillRecursions[1]` or `/b meb lift air radius[2]`<br>

**Permission**: `metabrushes.metaerodeblend`<br>

**Description**:<br>
The MetaErodeBlend brush is essentially a combination of the MetaErode brush and MetaBlend brush. It will accept the parameters for both brushes. Using the gunpowder will generally make the brush do the opposite of whatever the brush is set for.

**Argument Explanation**:<br>
*Please see the `MetaErode` and `MetaBlend` Brushes documentation for more information.

***

## MetaErode Brush<br>

**Command Syntax**:<br>`/b me [preset]`<br>or<br>`/b me erosionFaces[integer] fillFaces[integer] erosionRecursions[integer] fillRecursions[integer] threshold[decimal]`<br>

**Example**: `/b me erosionFaces[3] fillFaces[3] erosionRecursions[1] fillRecursions[1] threshold[0.85]`<br>

**Permission**: `metabrushes.metaerode`<br>

**Description**:<br>
The MetaErode brush is a combination of the Erode brush from VoxelSniper and the MetaBlend brush from MetaBrushes. 

**Argument Explanation**:<br>
`/b me [preset] threshold[decimal] erosionFaces[integer] fillFaces[integer] erosionRecursions[integer] fillRecursions[integer]`<br>
`[preset] -- a preset for erosion, such as melt or fill`<br>
`erosionFaces[integer] -- number of faces for erosion iteration`<br>
`fillFaces[integer] -- number of faces for fill iteration`<br>
`erosionRecursions[integer] -- number of recursions erosion iteration`<br>
`fillRecursions[integer] -- number of recursions fill iteration`<br>
`threshold[decimal] -- multiplier of smoothing intensity threshold`<br>

**Presets**:<br>
`/b me melt`<br>
`/b me fill`<br>
`/b me smooth`<br>
`/b me lift`<br>

***

## MetaBlend Brush<br>

**Command Syntax**:<br>`/b mbb threshold[decimal] radius[integer] air/liquid`<br>

**Example**: `/b mbb radius[1] threshold[1.0] air liquid`<br>

**Permission**: `metabrushes.metablend`<br>

**Description**:<br>
The MetaBlend brush is designed to blend the materials in an area. Its intensity can be controlled with `threshold` and `radius`. The `air` parameter will toggle letting the brush replace blocks with air. The `liquid` parameter will toggle letting the brush replace liquids with other nearby blocks.

**Argument Explanation**:<br>
`/b mbb radius[integer] threshold[decimal] air/liquid`<br>
`radius[integer] -- determines the radius of the blending algorithm at each block`<br>
`threshold[decimal] -- multiplier of blending intensity`<br>
`air -- toggles letting the brush replaces blocks with air`<br>
`liquid -- toggles letting the brush replace liquids with other nearby blocks`<br>

***
## Directional Overlay Brush<br>

**Command Syntax**: `/b dover depth[integer] mode`<br>

**Example**: `/b dover depth[10] all` or `/b dover depth[10] vision`<br>

**Permission**: `metabrushes.directionaloverlay`<br>

**Description**:<br>
The DirectionalOverlay brush behaves similarly to the overlay brush in VoxelSniper, but acting in a specified direction. The first two clicks of the arrow allow you to set the direction. The third click clears the direction. Gunpowder will perform an overlay in the current set direction. The `vision` parameter locks the direction to your line of sight. The `all` parameter will make it overlay all blocks, instead of just natural ones.<br>

_***BEWARE!!!*** The brush will continue for 128 blocks or until it hits enough blocks to reach your set depth._

***

## Enhanced Spline Brush<br>

**Command Syntax**: `/b es startRadius[integer] endRadius[integer] quality[integer] tension[decimal] continuity[decimal] bias[decimal]`<br>

**Example**: `/b es startRadius[10] endRadius[3] quality[10] tension[1.0] continuity[1.0] bias[1.0]`<br>

**Permission**: `metabrushes.enhancedspline`<br>

**Description**:<br>
The Enhanced Spline brush generates a TCB spline from the points you set using arrow. You can specify a `startRadius`, `endRadius`, and `quality`. You can also specify `tension`, `continuity`, and `bias`. Once you have set your points using the arrow, use the gunpowder to set the spline with your specified `/v` material.

**Recommended Presets**:<br>
`/b es startRadius[10] endRadius[0] quality[10] tension[0] continuity[0] bias[0]` -- This can get you a nice smooth winding cone shape depending how you set your points.<br>
`/b es startRadius[10] endRadius[10] quality[10] tension[0] continuity[0] bias[0]` --  This gets you a nice tube.<br>

***

## MetaSnow Brush<br>

**Command Syntax**: `/b ms radius[integer] height[integer] -d/distance -t/terrain -s/smooth`<br>

**Example**: `/b ms radius[2] height[1] -s` or `/b ms radius[2] height[1] smooth`<br>

**Permission**: `metabrushes.metasnow`<br>

**Description**:<br>
The MetaSnow brush is amazing for creating smooth and flowing snowy landscapes. The arrow will allow the user to apply snow to the surface of terrain, and the gunpowder will allow smooth any existing snow when used. The `radius` parameter will determine the radius of the smoothing algorithm for each block in the operation. Higher values will increase the amount of smoothing, while lower values will be less intense. The `height` parameter will determine the amount of height in snow to add to the brush. The height parameter will not affect the function of the gunpowder. The `-d`, `-t`, and `-s` parameters will toggle flags for making the arrow place snow with intensity based off distance from the center of the brush, make the smoothing algorithm ignore terrain, and enable smoothing after the arrow operation respectively. The gunpowder will perform only the smoothing algorithm to any snow within the area of the brush size.

**Recommended Presets**:<br>
`/b ms radius[5] height[0] distance smooth` -- This preset is useful for getting nice flowing smooth snowy hills.<br>

***
