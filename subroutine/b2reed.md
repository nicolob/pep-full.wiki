# `b2reed`

**Type:** subroutine

**Defined in:** `b2reed.f`

**Definition:** `subroutine B2REED(jd,fract,mplnt,kcall)`

## Description

```fortran
jd,fract  epoch to be in middle of second record
mplnt     planet number of body of interest
supply data to calling routine (indicated by kcall)
kcall = 1 sbreed
kcall = 2 screed
kcall = 3 szreed
kcall = 4 plreed
```


## Included Files

- `globdefs.inc`
- `b2dta.inc`
- `b2ydta.inc`
- `comdat.inc`
- `fcntrl.inc`
- `inodta.inc`
- `sbdta.inc`
- `scdta.inc`
- `tapdta.inc`
- `tapdtp.inc`

## Arguments

- `jd`
- `fract`
- `mplnt`
- `kcall`

## Calls

- [suicid](suicid)
- to

## Called By

- ...

## Notes

- ...
