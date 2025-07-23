# `propgu`

**Type:** subroutine

**Defined in:** `propgu.f`

**Definition:** `subroutine PROPGU(bthts, u, temp, nptr, rptr, npnp, np, has, nd)`

## Description

```fortran
propagate rhs from gain matrix
perform part of equation 20 of memo
g=i(k/k-1)*s
u(k)=(e-g)*u(k-1)
```


## Included Files

_None._

## Arguments

- `bthts`
- `u`
- `temp`
- `nptr`
- `rptr`
- `npnp`
- `np`
- `has`
- `nd`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
