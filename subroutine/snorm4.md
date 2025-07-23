# `snorm4`

**Type:** subroutine

**Defined in:** `snorm4.f`

**Definition:** `subroutine SNORM4(pvcol,pnames,b,sigma,nparam,nocorr,print,ncorp,`

**Author:** m.ash

**Created:** March 1972

## Description

```fortran
m.ash   march 1972  subroutine snorm4
calculate standard deviations and correlations
printout correlation matrix
read normal equations back into storage
```


```fortran
N O T E: pvcol and pnames arrays are expected to share storage
pvcol - work array
pnames- character work array
b     - input: covariance, returned as correlations
sigma - returned vector of std. devs.
nparam- number of equations
nocorr- if true, then skip correlation matrix
print - if true, then print normally, else, suppress all but errors
ncorp - extra number of correlation matrix rows to print
iicorr- array of matrix row numbers (see ncorp)
ibuf1 - if nonzero, dataset number to read parameter names from
ier   - returned count of errors
```


## Included Files

- `inodta.inc`

## Arguments

- _Not available._

## Calls

- ebcdix
- mvc
- pagchk
- page
- paghed
- pagset
- [timrit](timrit)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
