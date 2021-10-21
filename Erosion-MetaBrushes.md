### Hydrosion Brush:<br>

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

### Airosion Brush:<br>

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

### MetaErodeBlend Brush:<br>

**Command Syntax**:<br>`/b meb [preset]`<br>or<br>`/b meb erosionFaces[integer] fillFaces[integer] erosionRecursions[integer] fillRecursions[integer] water`<br>

**Example**: `/b meb erosionFaces[3] fillFaces[3] erosionRecrusions[1] fillRecursions[1]` or `/b meb lift air radius[2]`<br>

**Permission**: `metabrushes.metaerodeblend`<br>

**Description**:<br>
The MetaErodeBlend brush is essentially a combination of the MetaErode brush and MetaBlend brush. It will accept the parameters for both brushes. Using the gunpowder will generally make the brush do the opposite of whatever the brush is set for.

**Argument Explanation**:<br>
*Please see the `MetaErode` and `MetaBlend` Brushes documentation for more information.

***

### MetaErode Brush:<br>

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

### MetaBlend Brush:<br>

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
