### Hydrosion Brush:<br>

**Command Syntax**: `/b hydro c[Particle Count] r[Radius] l[Lifetime] m[Intensity Threshold Multiplier]`<br>

**Example**: `/b hydro c10 r3 l150 m1.0`<br>

**Permission**: `metabrushes.hydrosion`<br>

**Description**:<br>
Simulates hydraulic erosion starting from a number of points `c` that last a lifetime `l` rolling down the landscape. The intensity of the erosion is based off the multiplier `m` and the radius of the erosion `r`. Your brush size will determine the area droplets can begin in. Leaving the `m` value at 0.0 will make erosion automatically adjust based off sediment collected.

**Recommended Presets**:<br>
`/b hydr c10 l100 r2` with `/b 10` and `/v (material)` such as wool. After using arrow a few times to set some paths, replace wool with air.<br>
`/b hydr c1 l100 r2` with `/b of 0` - This lets you set a single path beginning exactly where you click.<br>
`/b hydr c1 l50 r10` with `/b of 0` - This lets you get a rather short and wide path. (may be slower to execute)<br>

Click below to go to the video!<br>

[![MetaBrushes Hydrosion Example](https://i.imgur.com/aKFCfKy.png?1)](https://youtu.be/7jJyUHGWpSY "MetaBrushes Hydrosion Example")

***

### Airosion Brush:<br>

**Command Syntax**: `/b wind c[particle count] l[lifetime] r[wind stream ending radius] m[intensity threshold multiplier]`<br>

**Example**: `/b wind c20 l150 r3 m0.5`<br>

**Permission**: `metabrushes.airosion`<br>

**Description**:<br>
The Airosion brush will launch wind streams starting from an area of your brush size centered on your position towards the direction you are looking that will tear away the surfaces it comes in contact with as it travels. The streams will conform to and follow the shape of the surfaces it meets, and only tear away the surface blocks of a radius you define from the center of the stream. New streams are generated on each brush operation. In the future, gunpowder will allow you to repeat the latest streams generated with each use. The brush is similar to Hydrosion brush in that each stream has a specified lifetime. Improvements will be made in future updates.

**Argument Explanation**:<br>

`/b wind r[decimal] l[integer] c[integer]`<br>
`c[integer] -- defines the number of wind streams to generate`<br>
`r[integer] -- defines how wide the wind stream should be which determines how much of the surface it tears away`<br>
`l[integer] -- defines the lifetime of the wind streams generated`<br>

**Recommended presets:**<br>
`/b wind c30 r3 l150` with `/b 30` and `/v air`, click a few times in the same direction while hovering a bit away from the area. Then smooth the area with a smoothing tool such as MetaBlend brush, `/b mbb`, or MetaErode brush smooth preset `/b me smooth`. <br>

***

### ErodeBlend Brush:<br>

**Command Syntax**:<br>`/b eb [preset]`<br>or<br>`/b eb e[erosion faces] f[fill faces] E[erosion recursions] F[fill recursions] water`<br>

**Example**: `/b eb e3 f3 E1 F1`<br>

**Permission**: `metabrushes.erodeblend`<br>

**Description**:<br>
The ErodeBlend brush is essentially a combination of the Erode brush and BlendBall brush from VoxelSniper. It has multiple presets and an optional argument to toggle including or excluding water from being affected by the brush. Using the gunpowder will generally make the brush do the opposite of whatever the brush is set for.

**Argument Explanation**:<br>
`/b eb [preset] e[integer] f[integer] E[integer] F[integer]`<br>
`water` -- toggle include or exclude (default: exclude) water<br>
`[preset]` -- a preset for erosion, such as melt or fill<br>
`e[integer]` -- number of faces for erosion iteration<br>
`f[integer]` -- number of faces for fill iteration<br>
`E[integer]` -- number of recursions erosion iteration<br>
`F[integer]` -- number of recursions fill iteration<br>

**Presets**:<br>
`/b eb melt`<br>
`/b eb fill`<br>
`/b eb lift`<br>
`/b eb smooth`<br>

***

### MetaErode Brush:<br>

**Command Syntax**:<br>`/b me [preset]`<br>or<br>`/b me e[erosion faces] f[fill faces] E[erosion recursions] F[fill recursions] i[intensity threshold multiplier] r[smoothing radius]`<br>

**Example**: `/b me e3 f3 E1 F1 i0.85 r1`<br>

**Permission**: `metabrushes.metaerode`<br>

**Description**:<br>
The MetaErode brush is a combination of the Erode brush from VoxelSniper and the MetaBlend brush from MetaBrushes. 

**Argument Explanation**:<br>
`/b me [preset] i[decimal] r[integer] e[integer] f[integer] E[integer] F[integer]`<br>
`[preset] -- a preset for erosion, such as melt or fill`<br>
`e[integer] -- number of faces for erosion iteration`<br>
`f[integer] -- number of faces for fill iteration`<br>
`E[integer] -- number of recursions erosion iteration`<br>
`F[integer] -- number of recursions fill iteration`<br>
`i[decimal] -- multiplier of smoothing intensity threshold`<br>
`r[integer] -- radius of smoothing area`<br>

**Presets**:<br>
`/b me melt`<br>
`/b me fill`<br>
`/b me smooth`<br>
`/b me lift`<br>

***
