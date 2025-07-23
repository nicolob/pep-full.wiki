# `monlib`

**Type:** subroutine

**Defined in:** `monlib.f`

**Definition:** `subroutine MONLIB(mnrt1,ilib,inert)`

**Author:** ash/freed

**Created:** October 1968

## Revision History

- modified sept 1972 by r.w.king to calculate angles for lunar

## Description

```fortran
ash/freed   oct 1968    subroutine monlib
koziel formulation of moon rotation-libration
modified sept 1972 by r.w.king to calculate angles for lunar
rotation integration
```


```fortran
mnrt1= 0 lunorb or rotmat is calling routine
= 1 mrtfn is calling routine
ilib= 0 input angles are tau,rho,isig and derivatives
= 1 input angles are psi,theta,phi (mod) and derivatives
inert = 0 ecliptic rates are mod, noninertial
inert = 1 ecliptic rates are inertial w.r.t. epoch
moon rotation-libration matrix (output of this routine)
```


## Included Files

- `globdefs.inc`
- `angles.inc`
- `empcnd.inc`
- `funcon.inc`
- `mnrtlb.inc`
- `precmn.inc`
- `prtcod.inc`

## Arguments

- `mnrt1`
- `ilib`
- `inert`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
