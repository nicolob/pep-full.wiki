# `nrmrit`

**Type:** subroutine

**Defined in:** `nrmrit.f`

**Definition:** `subroutine NRMRIT(title, b, nsize, measmt, switch)`

## Description

```fortran
print out lower diagonal matrix
title  - 32-byte name for the matrix
b      - matrix (in lower diagonal form)
nsize  - dimension of matrix
measmt - number of observations included in the matrix
switch - logical flag: true if matrix to be printed
```


## Included Files

- `inodta.inc`

## Arguments

- `title`
- `b`
- `nsize`
- `measmt`
- `switch`

## Calls

- [ebcdi](ebcdi)
- pagchk
- page
- paghed
- pagset

## Called By

- ...

## Notes

- ...
