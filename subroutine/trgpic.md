# `trgpic`

**Type:** subroutine

**Defined in:** `trgpic.f`

**Definition:** `subroutine TRGPIC(kick)`

## Description

```fortran
for planet observations...
interpolate for target body ic partial from embary tape if it's
there. note that if target body affects earth motion the partial
must be integrated for correct results.
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `ltrapx.inc`
- `mtrapx.inc`
- `number.inc`
- `obscrd.inc`
- `partcm.inc`
- `pemctl.inc`
- `stats.inc`
- `tapdta.inc`

## Arguments

- `kick`

## Calls

- cpartc
- cpartl
- pbdic
- pbdprm
- pcops
- pcopy
- suicid

## Called By

- ...

## Notes

- ...
