# `nrmsav`

**Type:** subroutine

**Defined in:** `nrmsav.f`

**Definition:** `subroutine NRMSAV(scale,hedskp,nsize,iaprio,iptr)`

**Author:** m.e.ash

**Created:** November 1969

## Description

```fortran
m.e.ash   nov 1969    subroutine nrmsav
save normal equations onto disk if so indicated
scale the coefficient matrix and right side of the normal eqs
option with nsize.ne.nparam used only for call from
pprctl, not used for saving ne
iaprio - if >0, must combine imbedded a priori info from imat0(.).
otherwise, just copy from ibuf2
iptr - array of pointers for restoring a priori info
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `cureph.inc`
- `fcntrl.inc`
- `filtim.inc`
- `inodta.inc`
- `mcnfrm.inc`
- `nrmmat.inc`
- `restor.inc`
- `rtside.inc`
- `zeroes.inc`

## Arguments

- `scale`
- `hedskp`
- `nsize`
- `iaprio`
- `iptr`

## Calls

- cnstrn
- from
- [fwsig](fwsig)
- [newhed](newhed)
- [newpg](newpg)
- nrmfrm
- [nrmrit](nrmrit)
- nrmscl
- nrmset
- [qread](qread)
- [savhed](savhed)
- [suicid](suicid)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
