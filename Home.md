# Welcome to the MetaBrushes wiki!

Can't find what you're looking for? Join the discord at https://discord.gg/cYW8CNqYCa

***

## Versions:

Spigot 1.15.2+ -- Requires FastAsyncWorldEdit and FastAsyncVoxelSniper

Spigot 1.12.2 -- Requires FastAsyncVoxelSniper and VoxelSniper 5

Sponge 7.3.0 -- Requires VoxelSniper 8

All versions are accessible through my [Patreon](https://www.patreon.com/JayemCeekay)!

***

## Current Brushes:

_note: [ ] and <> are not required in commands_<br>
_Ex: /b mb m1.0_

**MetaBalls Brush:**<br>
/b mb m[decimal] -- _Places a metaball at the location you click that will blend into the surrounding area. Replace # with a number between 0.5 and 1.25. Values above 1.0 make the brush place less material, values below make it place more._

**MetaVoxels Brush:**<br>
/b mvx m[decimal] -- _Same as MetaBalls brush but in a cube area._

**MetaCylinders Brush:**<br>
/b mc m[decimal] <flip> -- _Places a cylinder of discs going upwards with a height equal to your voxelheight /vh that will attempt to blend into existing material. The flip parameter will make it go down from where you click instead._

## Brushes Coming Next Update

**MetaLift Brush**<br>
/b ml m[decimal] a[decimal] -- _Raises the terrain at each point based off the angle a and your intensity multiplier m._

**Hydrosion Brush**<br>
/b hydr r[decimal] m[decimal] c[integer] l[integer] -- _Simulates hydraulic erosion starting from a number of points c that last a lifetime l rolling down the landscape. The intensity of the erosion is based off the multiplier m and the radius of the erosion r. Gunpowder will repeat your previous arrow operations but with a continually smaller radius._

**Directional Overlay Brush**<br>
/b dover d[integer] <all> <vision> -- _Similar behavior as overlay brush, but acting in a specified direction. The first two clicks of the arrow allow you to set the direction. The third click clears the direction. Gunpowder will perform an overlay in the current set direction._
_The vision parameter locks the direction to your line of sight._
_The all parameter will make it overlay all blocks, instead of just natural ones._

**Enhanced Spline Brush**<br>
/b es sr[integer] er[integer] q[integer] t[decimal] c[decimal] b[decimal] -- _Generates a tcb spline from the points you set using arrow. You can specify a starting radius, ending radius, and quality setting with sr, er, and q. You can specify tension, continuity, and bias with t, c, and b._

**MetaSplines Brush:**<br>
/b ms r[decimal] m[integer] -- _Creates a MetaSpline using the points you set with the arrow, and finalize with gunpowder._