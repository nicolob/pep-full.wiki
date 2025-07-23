# `mensun`

**Type:** subroutine

**Defined in:** `mensun.f`

**Definition:** `subroutine MENSUN(jd, fract, xsun, k)`

## Description

```fortran
m. slade  feb. 1970           subroutine mensun
computation of approximate  solar position in rectangular
coordinates (equator and equinox of ref.epoch) for use in phase
corrections and  star occultations by moon
```


```fortran
if k=-1, velocity only
if k=0, position only
if k=1, position and velocity
distances in a.u.
velocity in  a.u./ephemeris days
```


## Included Files

- `nutprc.inc`

## Arguments

- `jd`
- `fract`
- `xsun`
- `k`

## Calls

- [suicid](suicid)

## Called By

- ...

## Notes

- ...
