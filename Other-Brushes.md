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
