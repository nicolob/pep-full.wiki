# `mulitr`

**Type:** subroutine

**Defined in:** `mulitr.f`

**Definition:** `subroutine MULITR(b, f, roa, v, buf, n, row, col)`

**Author:** ash

**Created:** October 1968

## Description

```fortran
f. amuchastegui/m. ash - october 1968 - subroutine mulitr
multer multiplies two matrices  a and  b, the first  a
is on a disk, and the other b is a triangular symmetric
matrix in storage (the calculated inverse of a), to calculate
each column of error matrix  f = i - a*b
as each column of f is calculated, half row of b is cleaned
up by  b = b + b*f      the cleaned-up part of b is not used
in subsequentes calculations of columns of f
```


## Included Files

- `inodta.inc`

## Arguments

- `b`
- `f`
- `roa`
- `v`
- `buf`
- `n`
- `row`
- `col`

## Calls

- stornd
- xadd
- xload8
- xmul8
- xstore
- xsub8

## Called By

- ...

## Notes

- ...
