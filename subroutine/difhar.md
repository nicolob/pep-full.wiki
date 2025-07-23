# `difhar`

**Type:** subroutine

**Defined in:** `difhar.f`

**Definition:** `subroutine DIFHAR(prmi, prms, l, n, m, ns, ndif, cdf, name1,`

## Description

```fortran
prmi - input nominal parameter values
prms - nominals from saved normal equations
l    - input l-vector (flags for adjustable parameters)
n    - size of input arrays
m    - size of saved array of nominals
ns   - multiplicity of arrays
ndif - count of differences in both adjustable and non-adjustable
(free and fixed) parameters
cdf  - control indicators
name1- first name of parameter group (8-char)
name2- second name (6-char)
```


## Included Files

- `restor.inc`

## Arguments

- _Not available._

## Calls

- difprt

## Called By

- ...

## Notes

- ...
