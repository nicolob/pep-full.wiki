# `solgr`

**Defined in:** `solgr.f`

**Created:** 1984

## Description


r.w.babcock - april 1984

compute general relativistic correction to force on sun-centered
body.  based on eq. (6.34) of will, theory and experiment in
gravitational physics, cambridge univ. press, 1981.
(actually this equation is in isotropic rather than harmonic
coordinates, but these are the same to 1st post-newtonian order).

ncall=-2 setup once per iteration of a given step for partials
ncall=-1 setup once per iteration of a given step for motion
ncall= 0 setup once per step
ncall= k evaluate acceleration for equation k.gt.0

array dimensions

## Included Files

- `globdefs.inc`

## Arguments

- ...

## Calls

- ...

## Called By

- ...

## Notes

- ...
