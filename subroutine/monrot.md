# `monrot`

**Type:** subroutine

**Defined in:** `monrot.f`

**Definition:** `subroutine MONROT(itype,psi,theta,phi,dpsi,dtheta,dphi)`

## Description

```fortran
itype=-1  determine euler angles from m.o.d. ecliptic
libration angles
itype=0  determine q matrix between equatorial and
selenodetic coordinate systems
itype=1  determine m.o.d. ecliptic libration angles from
euler angles
itpye=2  same as 1, but never print results to kout
psi, etc. are the euler angles and angle rates
```


## Included Files

- `globdefs.inc`
- `cassin.inc`
- `empcnd.inc`
- `funcon.inc`
- `inodta.inc`
- `mnrtlb.inc`
- `precmn.inc`

## Arguments

- `itype`
- `psi`
- `theta`
- `phi`
- `dpsi`
- `dtheta`
- `dphi`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
