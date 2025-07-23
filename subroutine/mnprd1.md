# `mnprd1`

**Type:** subroutine

**Defined in:** `mnprd1.f`

**Definition:** `subroutine MNPRD1(lice4)`

## Description

```fortran
j.f.chandler    2015 april   subroutine mnprd1
first five records of moon tape are read for n-body integration that
doesn't integrate the moon -- alternative to reading n-body
this routine therefore usurps the storage normally used by the
n-body reading routine
this routine is called if and only if ipert2 is positive
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `bddtaint.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `petina.inc`
- `prtpin.inc`
- `yvectrd1.inc`

## Arguments

- `lice4`

## Calls

- mnredp
- suicid
- xxrd1

## Called By

- ...

## Notes

- ...
