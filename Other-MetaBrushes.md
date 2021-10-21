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
