# `ctreed`

**Type:** subroutine

**Defined in:** `ctreed.f`

**Definition:** `subroutine CTREED(jdt,frt,tctat,ctmon)`

## Description

```fortran
jdt   - julian day number of desired epoch
(returned as 0 if date not on data set)
frt   - fraction of day since midnight (ct) on 'jdt'
tctat - output value of ct-at in sec (iteration is pointless)
ctmon - if true, tctat includes monthly term
```


## Included Files

- `fcntrl.inc`
- `inodta.inc`
- `obscrd.inc`
- `tabval.inc`

## Arguments

- `jdt`
- `frt`
- `tctat`
- `ctmon`

## Calls

- pagchk
- [ycoff](ycoff)

## Called By

- ...

## Notes

- ...
