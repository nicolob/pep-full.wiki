# `harshp`

**Type:** subroutine

**Defined in:** `harshp.f`

**Definition:** `subroutine HARSHP(lat,long,tmdly,topsec,lslope,slangl,`

## Description

```fortran
harshp accepts as arguments latitude and longitude in degrees,
time delay or a dummy variable, depending on whether lslope=1, or
lslope=2,respectively.if it is a slope measurement then slangl is
the angle form a line of longitued to the doppler axis, in radians
with the direction of increasing longitude being positive.
lscale=1 designates the legendre functions to be normalized.
tmdly is either incremented and returned, or contains the slope at
that point, i.e.- the tangent to the spherical harmonic expansion.
```


## Included Files

- `globdefs.inc`
- `empcnd.inc`
- `funcon.inc`
- `number.inc`
- `shpcom.inc`
- `shphar.inc`

## Arguments

- _Not available._

## Calls

- flatc
- [legndr](legndr)
- scale
- suicid

## Called By

- ...

## Notes

- ...
