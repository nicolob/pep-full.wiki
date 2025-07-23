# `prdgrd`

**Type:** subroutine

**Defined in:** `prdgrd.f`

**Definition:** `subroutine PRDGRD(l,ldim,lind,m,length)`

## Description

```fortran
continue to set up ipts and iptr vectors. ipts contains
complete topog. parameter set (all adjustable grid points),
but iptr is hardwired to contain only 4. therefore, jfk
is bumped for all l that are set, but lbj is bumped by
4 if any grid partials at all are anywhere in the complete
series.
```


## Included Files

- `globdefs.inc`
- `bernum.inc`
- `ktrap.inc`
- `wrkcompm.inc`
- `globdefs.inc`
- `bernum.inc`
- `ktrap.inc`
- `wrkcompm.inc`

## Arguments

- `l`
- `ldim`
- `lind`
- `m`
- `length`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
