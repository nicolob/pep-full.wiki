# `plpcrd`

**Type:** subroutine

**Defined in:** `plpcrd.f`

**Definition:** `subroutine PLPCRD(jd,fract)`

## Revision History

- revised 1977 feb

## Description

```fortran
j.f.chandler - 1976 sep
revised 1977 feb
read in planet tape for partials during integration of satellite.
supply interpolated positions, velocities, and partials wrt the
initial conditions or other parameters of the central body's (or
a target body's) orbit
planet tape is read either forward or backward in time
also performs the same functions for embary in a moon integration
called by morfn or sbfn
```


## Included Files

- `globdefs.inc`
- `emcke.inc`
- `emmips.inc`
- `funcon.inc`
- `inodta.inc`
- `orblun.inc`
- `prtcod.inc`
- `prtpin.inc`
- `tapdtplp.inc`
- `yvectplp.inc`

## Arguments

- `jd`
- `fract`

## Calls

- [ebcdi](ebcdi)
- emipt
- from
- lunorb
- pagchk
- plptrp
- suicid
- yplpcd

## Called By

- ...

## Notes

- ...
