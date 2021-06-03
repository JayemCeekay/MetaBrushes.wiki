# Welcome to the MetaBrushes wiki!

Can't find what you're looking for? Join the discord at https://discord.gg/cYW8CNqYCa

***

## Versions:

Spigot 1.16.5 -- Requires FastAsyncWorldEdit-637+ and FastAsyncVoxelSniper latest version

Spigot 1.12.2 -- Requires FastAsyncVoxelSniper and VoxelSniper 5 (version is currently outdated)

All versions are accessible through my [Patreon](https://www.patreon.com/JayemCeekay)!

***

## Current Brushes:

_note: [ ] and <> are not required in commands_<br>
_Ex: /b mb m1.0_

**MetaBalls Brush:**<br>
/b mb m[decimal] -- _Places a metaball at the location you click that will blend into the surrounding area. Replace # with a number between 0.5 and 1.25. Values above 1.0 make the brush place less material, values below make it place more._

> Example presets:<br>
> /b mb m1.0 with a brush size of /b 8 - 12.

**MetaVoxels Brush:**<br>
/b mvx m[decimal] -- _Same as MetaBalls brush but in a cube area._

> Example presets:<br>
> /b mvx m1.0 with a brush size of /b 8 - 12.

**MetaCylinders Brush:**<br>
/b mc m[decimal] <flip> -- _Places a cylinder of discs going upwards with a height equal to your voxelheight /vh that will attempt to blend into existing material. The flip parameter will make it go down from where you click instead._

> Example presets:<br>
> /b mc m1.0 flip with a /vh of 5 and /b of 8.

**Hydrosion Brush**<br>
/b hydr r[decimal] m[decimal] c[integer] l[integer] -- _Simulates hydraulic erosion starting from a number of points c that last a lifetime l rolling down the landscape. The intensity of the erosion is based off the multiplier m and the radius of the erosion r. Your brush size will determine the area droplets can begin in. Leaving the m value at 0.0 will make erosion automagically adjust based off sediment collected._

> Example presets:<br>
> /b hydr c10 l100 r2 with a /b of 10 and a /v of a placeholder such as wool. After using arrow a few times to set some paths, replace wool with air.<br>
> /b hydr c0 l100 r2 with a /b of 0. - This lets you set a single path beginning exactly where you click.<br>
> /b hydr c0 l50 r10 with a /b of 0. - This lets you get a rather short and wide path. (may be slower to execute)

**Directional Overlay Brush**<br>
/b dover d[integer] <all> <vision> -- _Similar behavior as overlay brush, but acting in a specified direction. The first two clicks of the arrow allow you to set the direction. The third click clears the direction. Gunpowder will perform an overlay in the current set direction._
_The vision parameter locks the direction to your line of sight._
_The all parameter will make it overlay all blocks, instead of just natural ones._<br>

_***BEWARE!!!*** The brush will continue for 128 blocks or until it hits enough blocks to reach your set depth._

> Example presets:<br>
> /b dover d3. Overlays to a maximum depth of 3 blocks in the direction you look.

**Enhanced Spline Brush**<br>
/b es sr[integer] er[integer] q[integer] t[decimal] c[decimal] b[decimal] -- _Generates a tcb spline from the points you set using arrow. You can specify a starting radius, ending radius, and quality setting with sr, er, and q. You can specify tension, continuity, and bias with t, c, and b._

> Example presets:<br>
> /b es sr10 er0 q10 t0 c0 b0. This can get you a nice smooth winding cone shape depending how you set your points.<br>
> /b es sr10 er10 q10 t0 c0 b0. This lets you get a nice tube.

**MetaSplines Brush:**<br>
/b ms r[decimal] m[integer] -- _Creates a MetaSpline using the points you set with the arrow, and finalize with gunpowder._

> Example presets:<br>
> /b ms r5 m1.0. This lets you make a nice river bed for plains like areas.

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

**A brush size of 0 is recommended, but not required!**


> Example presets:<br>
> /b mt tm0.25 bm3.0 ts22 bs28 th6 bh18 m1.0 -- creates a nice sloped terrace.

**ErodeBlend Brush:**<br>
/b eb [preset] water e[integer] f[integer] E[integer] F[integer]<br>
>water -- toggle include or exclude (default: exclude) water<br>
>[preset] -- a preset for erosion, such as melt or fill<br>
>e[integer] -- number of faces for erosion iteration<br>
>f[integer] -- number of faces for fill iteration<br>
>E[integer] -- number of recursions erosion iteration<br>
>F[integer] -- number of recursions fill iteration<br>

>Example presets:<br>
>/b e melt<br>
>/b e lift<br>
>/b e smooth<br>

**MetaErode Brush:**<br>
/b me i[decimal] r[integer] e[integer] f[integer] E[integer] F[integer] [preset]<br>
>[preset] -- a preset for erosion, such as melt or fill<br>
>e[integer] -- number of faces for erosion iteration<br>
>f[integer] -- number of faces for fill iteration<br>
>E[integer] -- number of recursions erosion iteration<br>
>F[integer] -- number of recursions fill iteration<br>
>i[decimal] -- multiplier of smoothing intensity threshold<br>
>r[integer] -- radius of smoothing area<br>

>Example presets:<br>
>/b me i0.5 r1 e5 f2 E1 F1<br>



**Stalag Brush:**<br>
/b stal m[decimal] r[integer] h[integer] flip axis easing<br>
>Multiplier: m[decimal] -- multiplier of smoothing intensity threshold<br>
>Smoothing radius: r[integer] -- radius of smoothing area<br>
>Height: h[integer] -- maximum height of brush<br>
>flip: determines brush direction when locked to axis<br>
>axis: determines if brush will be locked to axis<br>
>[easing]: determines shape of brush<br>


>Example presets:<br>
>/b stal axis h15 m0.66 r1 sine with a brush size of 9 and a voxel of stone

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

**Airosion Brush:**<br>

The Airosion brush will launch wind streams starting from an area of your brush size centered on your position towards the direction you are looking that will tear away the surfaces it comes in contact with as it travels. The streams will conform to and follow the shape of the surfaces it meets, and only tear away the surface blocks of a radius you define from the center of the stream. New streams are generated on each brush operation. In the future, gunpowder will allow you to repeat the latest streams generated with each use. The brush is similar to Hydrosion brush in that each stream has a specified lifetime. Improvements will be made in future updates.<br>

/b wind r[decimal] l[integer] c[integer]<br>
>Count: c[integer] -- defines the number of wind streams to generate.<br>
>Radius: r[integer] -- defines how wide the wind stream should be which determines how much of the surface it tears away.<br>
>Lifetime: l[integer] -- defines the lifetime of the wind streams generated.<br>

**Example presets:**<br>
/b wind c30 r3 l150 with a brush size of 30 and repeatedly click in the same spot while hovering a bit away from the area.<br>

**Please be careful as this brush is still experimental and could have issues**<br>

# UNLISTED BRUSHES COMING SOON

***

## Permissions:

* voxelsniper.brush.metaballs
* voxelsniper.brush.metacylinders
* voxelsniper.brush.metavoxels
* voxelsniper.brush.directionalOverlay
* voxelsniper.brush.hydrosion
* voxelsniper.brush.enhancedSpline
* voxelsniper.brush.metaterrace
* voxelsniper.brush.metasplines
* voxelsniper.brush.erodeblend
* voxelsniper.brush.metaerode
* voxelsniper.brush.metablend
* voxelsniper.brush.ridge
* voxelsniper.brush.stalag
* voxelsniper.brush.airosion