# `subscp`

**Type:** subroutine

**Defined in:** `subscp.f`

**Definition:** `subroutine SUBSCP(idopob)`

## Description

```fortran
subscp computes the latitude and longitude of the
sub-spacecraft point and the height of the spacecraft.
the longitude is put in dstf(2), the lat in dstf(3) and
the height in savb(48,1)
-180.lt.longitude.le.180 (measured east),
-90.le.latitude.le.90
height from center of planet in kilometers
this subroutine is turned on by ict(55)=1
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `coord.inc`
- `fcntrl.inc`
- `funcon.inc`
- `mnsprt.inc`
- `number.inc`
- `obscrd.inc`
- `sbcom.inc`
- `yvect.inc`

## Arguments

- `idopob`

## Calls

- prodct
- spotcd
- timinc

## Called By

- ...

## Notes

- ...
