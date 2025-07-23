# `skycor`

**Type:** subroutine

**Defined in:** `skycor.f`

**Definition:** `subroutine SKYCOR(ra,dec)`

## Description

```fortran
correct ra and dec for star catalog errors (assumed tied to
one independent variable, namely, ra).
ra  - input right ascension in radians (corrected on return)
dec - input declination in radians (corrected on return)
note: correction coefficients are in arc seconds
```


## Included Files

- `globdefs.inc`
- `funcon.inc`
- `ltrapx.inc`
- `shpcom.inc`
- `skymap.inc`

## Arguments

- `ra`
- `dec`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
