# `nrmict`

**Type:** subroutine

**Defined in:** `nrmict.f`

**Definition:** `subroutine NRMICT`

## Description

```fortran
ict(17)= 0 form both the left hand side (lhs) and the right hand
side (rhs) of the normal equations
ict(17)= 1 form the rhs only
ict(17)=-1 form the lhs only
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `bernum.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `filmis.inc`
- `filtim.inc`
- `inodta.inc`
- `ktrap.inc`
- `lcntrl.inc`
- `namobs.inc`
- `namtim.inc`
- `nrmmat.inc`
- `nrmwgt.inc`
- `obsdta.inc`
- `prdmov.inc`
- `rtside.inc`
- `wrkcompr.inc`
- `zeroes.inc`

## Arguments

- _Not available._

## Calls

- [fwsig](fwsig)
- [libcnd](libcnd)
- nrmcof
- nrmset
- pagchk
- paghed
- pagset
- [prdeqs](prdeqs)
- [prdobs](prdobs)
- rfilda
- [savhed](savhed)
- [timrit](timrit)
- to
- [wfilda](wfilda)
- [winsne](winsne)

## Called By

- ...

## Notes

- ...
