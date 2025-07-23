# `angdif`

**Type:** subroutine

**Defined in:** `angdif.f`

**Definition:** `subroutine ANGDIF(kathy)`

## Description

```fortran
kathy= 1  photographic observation (topocentric, referred to
equinox-equator of date, no aberration correction)
kathy= 2  photographic observation (topocentric with
all aberration removed referred to the mean
equinox and equator of ref. epoch) (astrographic)
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `coordxeq.inc`
- `coordoeq.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `ltrapobs.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `jdfrequv.inc`
- `param.inc`
- `sbcom.inc`
- `sitcrd.inc`
- `yvect.inc`

## Arguments

- `kathy`

## Calls

- cross
- dphcor
- horizn
- pltrp
- refrct
- sbtrp
- sctrp
- suicid
- timinc
- uvectr

## Called By

- ...

## Notes

- ...
