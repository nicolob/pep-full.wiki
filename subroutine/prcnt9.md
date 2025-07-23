# `prcnt9`

**Type:** subroutine

**Defined in:** `prcnt9.f`

**Definition:** `subroutine PRCNT9(jd,fract,jdate,nutpr,jd9,fract9)`

## Description

```fortran
Determine transformation between mean ecliptic and equator
of 1950.0 (JDATE=3).  Note that JDATE is not permitted to be 3 any
longer when this subroutine is called -- it would be changed to 2
and denoted by the values of JD and FRACT.
```


```fortran
JD    =Julian day number ("date")
FRACT = fraction of day from midnight
JDATE =0 NUTPR is output transformation matrix between
mean equinox & equator of epoch and mean equinox
& equator of date
=1 NUTPR is output transformation matrix between
mean equinox & equator of epoch and true equinox
& equator of date
=2 NUTPR is output transformation matrix between
mean equinox & equator of epoch and mean equinox
& ecliptic of date
=4 NUTPR is output transformation matrix between
mean equinox & equator of epoch and mean lunar
plane of date (x axis along intersection of mean
ecliptic and mean lunar plane of date)
=5 NUTPR is output transformation matrix between
mean equinox & equator of epoch and mean equinox
& true equator of date
JD9, FRACT9 = desired epoch
```


## Included Files

- `funcon.inc`

## Arguments

- `jd`
- `fract`
- `jdate`
- `nutpr`
- `jd9`
- `fract9`

## Calls

- [funarg](funarg)
- nutat
- [prces9](prces9)
- prodct

## Called By

- ...

## Notes

- ...
