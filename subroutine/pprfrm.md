# `pprfrm`

**Type:** subroutine

**Defined in:** `pprfrm.f`

**Definition:** `subroutine PPRFRM(b, iptra, iptrb, knum, mnum, jmat, mparam,`

## Description

```fortran
call variables:
|---------|--------|---------|---------|---------|
| ntype = |iptra = | iptrb = | knum =  | mnum =  |
|---------|--------|---------|---------|---------|
|   c     | iptrc  |  iptrc  |  ncparm |  ncparm |
|---------|--------|---------|---------|---------|
|   f     | iptrc  |  iptrd  |  ncparm |  ndparm |
|---------|--------|---------|---------|---------|
|   d     | iptrd  |  iptrd  |  ndparm |  ndparm |
|---------|--------|---------|---------|---------|
```


```fortran
terminology:
jrow, jcol are indices into c,d, or f (depending on ntype)
nused = number of locations used by previous rows of this
subarray
```


## Included Files

- `restor.inc`

## Arguments

- _Not available._

## Calls

- [qread](qread)
- suicid
- variables

## Called By

- ...

## Notes

- ...
