# `frmmve`

**Type:** subroutine

**Defined in:** `frmmve.f`

**Definition:** `subroutine FRMMVE(rst,ntop)`

## Description

```fortran
nrst = index for restored vector (jumps around in routine)
nsav = index for saved vector (increases monotonically in routine)
rst  = output restored right side or row of normal equations
sav  = input saved right side or row of normal equations
ntop = positive, maximum length of right side or row to be
restored
```


## Included Files

- `globdefs.inc`
- `anctrl.inc`
- `dtparm.inc`
- `ethhar.inc`
- `lcntrl.inc`
- `mcnfrm.inc`
- `mhrfrm.inc`
- `monhar.inc`
- `namtim.inc`
- `plnhar.inc`
- `psrstf.inc`
- `psrstm.inc`
- `restor.inc`
- `scoef4.inc`
- `zeroes.inc`

## Arguments

- `rst`
- `ntop`

## Calls

- frmbdy
- frmeqn
- [frmhar](frmhar)
- frmphs
- frmprm
- frmrbs
- frmsit
- [frmspt](frmspt)
- [frmstr](frmstr)
- spot
- suicid

## Called By

- ...

## Notes

- ...
