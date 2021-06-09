**Hydrosion Brush**<br>
/b hydr r[decimal] m[decimal] c[integer] l[integer] -- _Simulates hydraulic erosion starting from a number of points c that last a lifetime l rolling down the landscape. The intensity of the erosion is based off the multiplier m and the radius of the erosion r. Your brush size will determine the area droplets can begin in. Leaving the m value at 0.0 will make erosion automagically adjust based off sediment collected._

> Example presets:<br>
> /b hydr c10 l100 r2 with a /b of 10 and a /v of a placeholder such as wool. After using arrow a few times to set some paths, replace wool with air.<br>
> /b hydr c0 l100 r2 with a /b of 0. - This lets you set a single path beginning exactly where you click.<br>
> /b hydr c0 l50 r10 with a /b of 0. - This lets you get a rather short and wide path. (may be slower to execute)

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