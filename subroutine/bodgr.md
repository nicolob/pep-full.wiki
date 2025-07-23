# `bodgr`

**Type:** subroutine

**Defined in:** `bodgr.f`

**Definition:** `subroutine BODGR(rvec,rab,v,a,sumr)`

## Description

```fortran
Compute general relativistic correction to force on sun-centered body
for n-body integration.  Based on eq.  (6.34) of Will, Theory and
Experiment in Gravitational Physics, Cambridge Univ. Press, 1981.
(Actually this equation is in isotropic rather than harmonic
coordinates, but these are the same to 1st post-newtonian order).
```


```fortran
RVEC  - VECTORS TO BODY 1 FROM BODY 2
RAB   - DISTANCES
V     - VELOCITIES (IN SSBC FRAME)
A     - INDEX OF INTEGRATED BODY IN LIST NPLBDY
A < Nsun   EVALUATE ACCELERATION FOR BODY A
A = Nsun   SETUP ONCE PER ITERATION
SUMR  - RETURNED VECTOR GR ACCELERATION ON BODY A
```


```fortran
note on subscripts in this routine:
a,b,c (integers) match formula (6.34) or (6.78) in will
a is integrated body
last body in list is sun
```


## Included Files

- `globdefs.inc`
- `bodstf.inc`
- `intstf.inc`
- `param.inc`

## Arguments

- `rvec`
- `rab`
- `v`
- `a`
- `sumr`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
