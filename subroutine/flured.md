# `flured`

**Type:** subroutine

**Defined in:** `flured.f`

**Definition:** `subroutine FLURED(jdu,fru,isit)`

## Description

```fortran
jdu = JD of desired epoch
fru = fraction of a day past midnight of desired epoch
jdt,frt are the converted values using the time offset of the data
isit= 1 receiving site coordinates determined
isit= 2 sending site coordinates determined
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `obscrd.inc`
- `param.inc`
- `sitcrd.inc`

## Arguments

- `jdu`
- `fru`
- `isit`

## Calls

- [newpg](newpg)
- obspag
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
