# `etide`

**Type:** subroutine

**Defined in:** `etide.f`

**Definition:** `subroutine ETIDE(etide1,nvel,ns,kobj)`

**Author:** cappallo

**Created:** August 1978

## Description

```fortran
rw king and rj cappallo    august 1978   subroutine etide
interface between vetide and pep.  etide sets up
various vectors, calls vetide to calculate the solid body
tide raised by the sun and moon on the and alters the
appropriate site coordinates .
```


```fortran
etide1 = 0  first call of etide for a given site:
calculate tides and correct site coordinates
= 1  calls of etide on successive iterations for a
given site:  correct site coordinates but do
not recalculate tides
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `obscrd.inc`
- `param.inc`
- `sitcrd.inc`
- `tidal.inc`

## Arguments

- `etide1`
- `nvel`
- `ns`
- `kobj`

## Calls

- ierstid2
- [ierstide](ierstide)
- obspag
- of
- [vetide](vetide)

## Called By

- ...

## Notes

- ...
