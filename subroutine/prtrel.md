# `prtrel`

**Type:** subroutine

**Defined in:** `prtrel.f`

**Definition:** `subroutine PRTREL(ltest,nkb,kb,lparb,itype,kick,iswtch)`

## Description

```fortran
j.f. chandler  -  1977 sep
compute partial with respect to relativity motion factor, including
scale factor from 'hippo'.  if control 'ltest' does not indicate
a partial w.r.t. body rel. factor, then either a) suicid with usual
message if iswtch=0 or b) set iswtch to -1 and return if iswtch>0.
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `ltrapobs.inc`
- `obscrd.inc`
- `partcm.inc`

## Arguments

- `ltest`
- `nkb`
- `kb`
- `lparb`
- `itype`
- `kick`
- `iswtch`

## Calls

- cpartl
- suicid

## Called By

- ...

## Notes

- ...
