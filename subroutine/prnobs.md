# `prnobs`

**Type:** subroutine

**Defined in:** `prnobs.f`

**Definition:** `subroutine PRNOBS(nstop,iseq)`

**Author:** ash/forni

**Created:** August 1967

## Description

```fortran
ash/forni  august 1967  subroutine prnobs
check for consistency and
printout data for equinox-equator corrections,
data for planetary phase corrections, and
data for observation series changes,
error weighting and dummy observations.
```


## Included Files

- `globdefs.inc`
- `dltflg.inc`
- `eqenox.inc`
- `fcntrl.inc`
- `inodta.inc`
- `namtim.inc`
- `obsdta.inc`
- `phase.inc`
- `rdbias.inc`
- `skystf.inc`
- `sptcrd.inc`
- `stcord.inc`

## Arguments

- `nstop`
- `iseq`

## Calls

- [newpg](newpg)
- pagchk
- paghed
- pagset

## Called By

- ...

## Notes

- ...
