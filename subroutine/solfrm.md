# `solfrm`

**Type:** subroutine

**Defined in:** `solfrm.f`

**Definition:** `subroutine SOLFRM(imats,scale,key)`

## Description

```fortran
IMATS - Dataset containing saved solution and covariance.
SCALE - Vector of scale factors applied to standard deviations.
KEY   - Control switch passed to FRMHED to control reading of saved
headers from IMATS.
1=>read and print headers and adopt IC values
2=>read and print but don't adopt IC's
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `mcnfrm.inc`
- `nrmmat.inc`
- `numnum.inc`
- `restor.inc`
- `rtside.inc`

## Arguments

- `imats`
- `scale`
- `key`

## Calls

- [ebcdi](ebcdi)
- frmhed
- frmmve
- pagchk
- pagset
- suicid
- timrit
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
