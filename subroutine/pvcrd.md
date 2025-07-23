# `pvcrd`

**Type:** subroutine

**Defined in:** `pvcrd.f`

**Definition:** `subroutine PVCRD(jd,fract,nsite,k,nvel)`

## Description

```fortran
spot partials calculated for use by partl1
note that these partials assume a common transmit time for signals
received at each site.  this is an approximation for differenced
n-count observables.
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `empcnd.inc`
- `funcon.inc`
- `mnsprt.inc`
- `number.inc`
- `param.inc`
- `sbcom.inc`
- `scdta.inc`

## Arguments

- `jd`
- `fract`
- `nsite`
- `k`
- `nvel`

## Calls

- spotcd
- spotcv
- suicid

## Called By

- ...

## Notes

- ...
