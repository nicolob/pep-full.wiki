# `prdset`

**Type:** subroutine

**Defined in:** `prdset.f`

**Definition:** `subroutine PRDSET(nrmprd)`

## Description

```fortran
subroutine prdset - j.f.chandler - 1982 march
based on code from subroutine nrmict - m.e.ash, oct 1969
determine pointers for observation series and fill bernum common
called from nrmict or prdict
```


```fortran
determine klans1 for a second observed body (ncodf.gt.20)
(see also below statements label=1400 and label=1500)
klans1 is largely a flag to indicate tape reading
for a second object - the object itself is nps1
```


## Included Files

- `globdefs.inc`
- `bernum.inc`
- `eqenox.inc`
- `inodta.inc`
- `ktrap.inc`
- `namtim.inc`
- `phase.inc`
- `psrstf.inc`
- `rdbias.inc`
- `skystf.inc`
- `sptcrd.inc`
- `stcord.inc`
- `wrkcompr.inc`

## Arguments

- `nrmprd`

## Calls

- suicid

## Called By

- ...

## Notes

- ...
