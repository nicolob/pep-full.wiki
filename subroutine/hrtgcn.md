# `hrtgcn`

**Type:** subroutine

**Defined in:** `hrtgcn.f`

**Definition:** `subroutine HRTGCN(ncall)`

## Description

```fortran
subtract effect of target body harmonics on the central body
called from appropriate orbiter routine
j.f.chandler 1977 april
ncall=-2 setup once per iteration of a given step for partials
ncall=-1 setup once per iteration of a given step for motion
ncall= 0 setup once per step
ncall= k evaluate acceleration for equation k.gt.0
```


## Included Files

- `globdefs.inc`
- `cnthar.inc`
- `emmips.inc`
- `fcntrl.inc`
- `fmmips.inc`
- `intstf.inc`
- `param.inc`
- `petuna.inc`
- `sbembr.inc`
- `sbrot.inc`
- `sbstuf.inc`
- `sbthng.inc`
- `trghar.inc`
- `yvectplp.inc`

## Arguments

- `ncall`

## Calls

- legnd2
- legndr
- newpgt

## Called By

- ...

## Notes

- ...
