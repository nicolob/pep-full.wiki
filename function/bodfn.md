# `bodfn`

**Type:** function

**Defined in:** `bodfn.f`

**Definition:** `real*10 function BODFN(k,j,s)`

## Description

```fortran
get heliocentric positions and velocities of planets
if moon is being integrated simultaneously, the integrated quantity
is the geocentric moon position, and we still have the heliocentric
position of the embary as the "planet" position being integrated
```


```fortran
this block of code used when earth and moon
effects on other bodies are considered separately
here, we set the moon position and velocity vectors and replace the
embary position and velocity with the corresponding earth quantities
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `bdctrl.inc`
- `bddtaint.inc`
- `bodstf.inc`
- `ellips.inc`
- `funcon.inc`
- `intstf.inc`
- `orblun.inc`
- `output.inc`
- `param.inc`
- `prtcod.inc`

## Arguments

- `k`
- `j`
- `s`

## Calls

- bdast0
- bdastf
- [bodgr](bodgr)
- [elipt](elipt)
- [lunorb](lunorb)
- [mnpcrd](mnpcrd)
- [prtcrd](prtcrd)

## Called By

- ...

## Notes

- ...
