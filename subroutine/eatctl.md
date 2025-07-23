# `eatctl`

**Type:** subroutine

**Defined in:** `eatctl.f`

**Definition:** `subroutine EATCTL(icall,active,kick,kobj,eatcor)`

**Author:** r.king

**Created:** March 1978

## Description

```fortran
r.king      march 1978   subroutine eatctl
calculates the effect of the earth's neutral atmosphere
on delay and delay rate for use with all radio and laser-
ranging observables
```


```fortran
this code to be changed when old routines removed from pep
and new atmosphere parameters added.  stored quanties should
represent 1-way path delays and partl1 should compute observable
partials.
```


## Included Files

- `globdefs.inc`
- `coord.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `number.inc`
- `param.inc`
- `prpgat.inc`
- `radcrd.inc`

## Arguments

- `icall`
- `active`
- `kick`
- `kobj`
- `eatcor`

## Calls

- eatzdl
- suicid

## Called By

- ...

## Notes

- ...
