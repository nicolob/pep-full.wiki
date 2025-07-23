# `shppar`

**Type:** subroutine

**Defined in:** `shppar.f`

**Definition:** `subroutine SHPPAR(kick,dlyrad)`

**Author:** cappallo/ash

**Created:** August 1970

## Revision History

- modified june,1978 by r.b. goldstein and j. chandler

## Description

```fortran
cappallo/ash   august 1970  subroutine shppar
modified june,1978 by r.b. goldstein and j. chandler
shppar calculates partial derivatives of height(lslope=1) or
slope(lslope=2) of a planetary surface wrt spherical harmonic
coefficients.
it is assumed that /legend/ contains leg. poly. for this co-lat.
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `ltrapx.inc`
- `mtrapx.inc`
- `shpcom.inc`
- `shphar.inc`

## Arguments

- `kick`
- `dlyrad`

## Calls

- grdpar
- pcops
- pcopy

## Called By

- ...

## Notes

- ...
