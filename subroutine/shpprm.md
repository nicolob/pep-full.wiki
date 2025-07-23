# `shpprm`

**Type:** subroutine

**Defined in:** `shpprm.f`

**Definition:** `subroutine SHPPRM(model,cycle,prefix,k,names,nshp,ngrid,xnom)`

## Description

```fortran
altitude grid-local model, nshp=2
there are ngrid coefficients stored as
real*4 variables in the real*8 shape array
a pair of r*4 coefs for a given planet
can be extracted at every applicable element
of shape (each pair separated by 'cycle' elements)
```


## Included Files

- `globdefs.inc`

## Arguments

- `model`
- `cycle`
- `prefix`
- `k`
- `names`
- `nshp`
- `ngrid`
- `xnom`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
