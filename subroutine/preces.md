# `preces`

**Type:** subroutine

**Defined in:** `preces.f`

**Definition:** `subroutine PRECES(tt)`

**Author:** ash/amuchastegui

**Created:** September 1968

## Description

```fortran
ash/amuchastegui    sept 1968     subroutine preces
calculate precession matrix and mean obliquity and also
derivatives of precession w.r.t. time and precession,obliquity
constants
```


```fortran
Note that the precession matrix used to calculate the Moon
rotation does not include the ad hoc small rotations used to
rotate Earth sites--this allows separate determination of Earth
and Moon orientation.
partial of precesion matrix with respect
to precession constant (seconds of arc per century)
```


## Included Files

- `globdefs.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `leon.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`

## Arguments

- `tt`

## Calls

- fulrot
- obspag
- prodct
- smlrot

## Called By

- ...

## Notes

- ...
