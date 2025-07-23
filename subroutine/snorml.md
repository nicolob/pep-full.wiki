# `snorml`

**Type:** subroutine

**Defined in:** `snorml.f`

**Definition:** `subroutine SNORML(scale)`

**Author:** ash/amuchastegui

**Created:** November 1968

## Description

```fortran
ash/amuchastegui   nov 1968    subroutine snorml
inversion of coefficient matrix and solution of double precision
normal equations with extended precision intermediate steps
using fact that coefficient matrix is symmetric
```


```fortran
solve normal equations and determine inverse of coefficient
matrix with double precision arithmetic using fact that
matrix is symmetric
gauss-jordan method with pivots on diagonal
```


```fortran
*  start=4000
calculate standard deviations and correlations,
printout correlation matrix, read normal equations
back into storage
```


## Included Files

- `aprtbf.inc`
- `correl.inc`
- `fcntrl.inc`
- `filtim.inc`
- `inodta.inc`
- `nrmmat.inc`
- `rtside.inc`

## Arguments

- `scale`

## Calls

- cnstri
- derank
- [fwsig](fwsig)
- [mulerr](mulerr)
- [nrmrit](nrmrit)
- pagchk
- prodct
- [savhed](savhed)
- [snorm2](snorm2)
- snorm4
- [snorm5](snorm5)
- [snorm6](snorm6)
- [syminq](syminq)
- [syminv](syminv)
- [syminx](syminx)
- [timrit](timrit)

## Called By

- ...

## Notes

- ...
