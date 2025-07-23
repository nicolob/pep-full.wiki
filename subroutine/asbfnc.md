# `asbfnc`

**Type:** subroutine

**Defined in:** `asbfnc.f`

**Definition:** `subroutine ASBFNC(ncall)`

## Description

```fortran
calculate effect on motion and partials of the distributed belts
of asteroids (or other similar belts).  this subroutine replaces
code formerly found in solprb or plnorb.  it has been completely
re-implemented to
(a) get the correct force term,
(b) improve convergence near the sphere of ring radius,
(c) calculate correct partials for inclination and node, and
(d) speed up the calculations.
```


```fortran
ncall=-2 setup once per iteration of a given step for partials
ncall=-1 setup once per iteration of a given step for motion
ncall= 0 setup once per step
ncall= k evaluate acceleration for equation k.gt.0
```


```fortran
assume a belt around a planet affects only that planet's satellites
ibd=1 -> force on body
2 -> force on center
jbd=1 -> body relative to sun
2 -> center rel. to sun
3 -> body rel. to center
```


## Included Files

- `globdefs.inc`
- `astroi.inc`
- `intstf.inc`
- `petuna.inc`
- `sbstuf.inc`
- `sbthng.inc`

## Arguments

- `ncall`

## Calls

- legnd2
- [legndr](legndr)

## Called By

- ...

## Notes

- ...
