# `vlrtrd`

**Type:** subroutine

**Defined in:** `vlrtrd.f`

**Definition:** `subroutine VLRTRD(v1, v2, v3, scal, n, nvlcn)`

## Description

```fortran
j.f.chandler   1978 may
calculate apparent velocities and time rates due to light time
also calculate light time iteration correction factors for ptls
input:
v1,v2,v3 - true velocities of receive, reflect, send points
scal - 1/c in appropriate units
n - control integer with packed bits ---
1: do receive-reflect (must be on)
2: do reflect-send
4: do velocity setup in xsitep
8: correct velocity vectors that were passed
nvlcn - assumed zero for now.  if greater than zero, then
velocities must be offset by corresponding 'center
of mass of solar system' velocities, which should be
available in common somewhere
```


## Included Files

- `coord.inc`
- `fcntrl.inc`
- `rtrdvl.inc`

## Arguments

- `v1`
- `v2`
- `v3`
- `scal`
- `n`
- `nvlcn`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
