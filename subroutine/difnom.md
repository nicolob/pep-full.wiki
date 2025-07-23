# `difnom`

**Type:** subroutine

**Defined in:** `difnom.f`

**Definition:** `subroutine DIFNOM(ic, irc, dif)`

## Description

```fortran
subroutine difnom - j.f.chandler - 1980 may
based on subr. frmmve - m.e.ash, 1970 feb
compare input nominal values with those just read from sne
data set.  optionally, copy sne values into current
storage.  form and return difference vector (saved-input) of
all adjustable parameters.
return count of non-zero differences
arguments
```


## Included Files

- `globdefs.inc`
- `anctrl.inc`
- `dtparm.inc`
- `empcnd.inc`
- `ethhar.inc`
- `fcntrl.inc`
- `inodta.inc`
- `lcntrl.inc`
- `mcnfrm.inc`
- `mhrfrm.inc`
- `monhar.inc`
- `namtim.inc`
- `param.inc`
- `plnhar.inc`
- `psrstf.inc`
- `psrstm.inc`
- `restor.inc`
- `scoef4.inc`
- `wrkcomrs.inc`

## Arguments

- `ic`
- `irc`
- `dif`

## Calls

- difbdy
- difeqn
- difgrd
- difhar
- difphs
- difpm4
- difprm
- difpts
- difrbs
- difsit
- difspt
- difstr
- newpg
- spot
- zfill

## Called By

- ...

## Notes

- ...
