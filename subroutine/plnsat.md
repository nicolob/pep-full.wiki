# `plnsat`

**Type:** subroutine

**Defined in:** `plnsat.f`

**Definition:** `subroutine PLNSAT(ncall)`

**Author:** relativity

**Created:** added 1978

## Description

```fortran
ncall=-2 setup once per iteration of a given step for partials
ncall=-1 setup once per iteration of a given step for motion
ncall= 0 setup once per step
ncall= k evaluate acceleration for equation k.gt.0
relativity added 1978 sep - j.f.chandler
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `intstf.inc`
- `param.inc`
- `petuna.inc`
- `sbstuf.inc`
- `sbthng.inc`

## Arguments

- `ncall`

## Calls

- [hrtgcn](hrtgcn)
- newpgt

## Called By

- ...

## Notes

- ...
