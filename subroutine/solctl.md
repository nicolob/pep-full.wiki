# `solctl`

**Type:** subroutine

**Defined in:** `solctl.f`

**Definition:** `subroutine SOLCTL(b, getipt)`

**Author:** r.reasenberg/d.white

**Created:** January 1974

## Description

```fortran
r.reasenberg/d.white   jan 1974   subroutine solctl
increment normal equations with saved normal equations and solve
or restore saved solution (for maximum liklihood estimator
or kalman-bucy filter)
```


```fortran
set icv(6) for dipsnec control from ict(76)
ict(76)= 0 no dipsnec operations
2 flag differences between adjustable nominals
4 flag differences between all nominals
6 copy nominals from imat0(1)
10+n same as n, but also correct rhs for differences
```


## Included Files

- `aprtbf.inc`
- `ciptrx.inc`
- `fcntrl.inc`
- `inodta.inc`
- `obsdta.inc`
- `rtsidesl.inc`
- `scail.inc`

## Arguments

- `b`
- `getipt`

## Calls

- addsd
- nrmfrm
- nrmsav
- pagchk
- pagset
- [pprctl](pprctl)
- setsd
- snorml

## Called By

- ...

## Notes

- ...
