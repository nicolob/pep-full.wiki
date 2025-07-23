# `nrmscq`

**Type:** subroutine

**Defined in:** `nrmscq.f`

**Definition:** `subroutine NRMSCQ(b, scale, nsize, side, msize, print)`

**Author:** m.e.ash

**Created:** November 1969

## Description

```fortran
subroutine nrmscl - j.f.chandler - 1980 jan
derived from m.e.ash   nov 1969    subroutine nrmsav
scale the coefficient matrix and right side of the normal eqs
note: scaled diagonal elements are not generally equal to 1,
since scale factors are truncated to nearest r*8 value
```


```fortran
b - normal equation matrix (of size nsize)
scale(i)=1/sqrt(diagonal element i)   (output)
nsize - number of normal equations
side - vector of right hand sides
msize - if 0 then no rhs
print - if true then print scale factors
```


## Included Files

- `inodta.inc`

## Arguments

- `b`
- `scale`
- `nsize`
- `side`
- `msize`
- `print`

## Calls

- pagchk

## Called By

- ...

## Notes

- ...
