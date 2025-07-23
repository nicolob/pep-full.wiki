# `ertorb`

**Type:** subroutine

**Defined in:** `ertorb.f`

**Definition:** `subroutine ERTORB(ncall)`

**Author:** amuchastegui

**Created:** October 1969

## Description

```fortran
ash / amuchastegui - october 1969 - subroutine ertorb
computations for forces on earth satellite motion due to
earth shadow, radiation pressure (direct and reflected),
air drag, charge drag, satellite thrustors and sensors, etc.
```


```fortran
ncall=-2 setup once per iteration of a given step for partials
ncall=-1 setup once per iteration of a given step for motion
ncall= 0 setup once per step
ncall= k evaluate acceleration for equation k.gt.0
```


```fortran
kp(81)= kreflt*10+ kdirct
kdirct=0 no radiation pressure
=1 direct radiation,exact shadow
=2 direct radiation,approx. shadow.(not coded)
=3 direct radiation, no shadow
```


## Included Files

- `globdefs.inc`
- `cnthar.inc`
- `engstf.inc`
- `gleaks.inc`
- `intstf.inc`
- `lothrf.inc`
- `output.inc`
- `petuna.inc`
- `sbstuf.inc`
- `sbthng.inc`

## Arguments

- `ncall`

## Calls

- albedo
- cross
- ertrel
- infred
- lesthp
- ndsrad
- sbeng
- shadow
- suicid
- to

## Called By

- ...

## Notes

- ...
