# `sctrp`

**Type:** subroutine

**Defined in:** `sctrp.f`

**Definition:** `subroutine SCTRP(idum, jd, fract, nvel, lcntl, i12i)`

## Description

```fortran
j.f.chandler, 1977 may
this is a control routine for interpolating a body from its
integration tape (or n-body tape)
input parameters:
jd        integer value of the coord. time of the desired pt
fract     fractional part of the coordinate time of the point
nvel  = 0 positions determined
1 velocities determined
-1 velocities determined from position y-vectors
lcntl = 0 use results of last call if possible
1 do not use results (must recalculate y vectors)
-1 same as 0, except that nb1 is forced to 2 (this may
require some otherwise unnecessary y-vector setups)
lcntl must be set to 1 the first time the routine is called
i12     controls which psc and xsc vectors are used
output is put in xsc(*,i12) vector
```


```fortran
enter here to get acceleration for same (jd,fract) as last
call. for everett method, uses whichever y vectors are
available and corresponding differentiating interpolation.
for hermite method, will have to calculate new y vector.
results go into xsca.
```


## Included Files

- `globdefs.inc`
- `sbcom.inc`
- `scdta.inc`
- `scdtavtp.inc`
- `spqind.inc`
- `trpcom.inc`

## Arguments

- `idum`
- `jd`
- `fract`
- `nvel`
- `lcntl`
- `i12i`

## Calls

- [evtrp](evtrp)
- [hrtrp](hrtrp)
- if

## Called By

- ...

## Notes

- ...
