# `frmhed`

**Type:** subroutine

**Defined in:** `frmhed.f`

**Definition:** `subroutine FRMHED(imats,qmat,subscr,key,ippr,iprnt)`

**Author:** m.e.ash

**Created:** February 1970

## Revision History

- modified for filter oct 1970  r.reasonberg

## Description

```fortran
m.e.ash   feb 1970    subroutine frmhed
read information records on saved normal equations tape
modified for filter oct 1970  r.reasonberg
expanded print paul macneil may, 1978
```


```fortran
imats = tape that is read
qmat,subscr = just used for a nice printout title
key  = 0 skip records with control integers (assume they are same
as on a previous tape that was read)
key.gt.0 read records with control integers
key  = 1 printout heading information for input saved normal eqs
key  = 2 skip restoring planet ic's from sne
ippr is returned to calling subroutine
ippr = 0 nrm eqns are not partially pre-reduced
ippr = 1 nrm eqns are in partially pre-reduced format
iprnt - code to govern printout: if 0 suppress print
```


## Included Files

- `globdefs.inc`
- `dtparm.inc`
- `empcnd.inc`
- `eqenxm.inc`
- `fcntrl.inc`
- `inodta.inc`
- `lcntrl.inc`
- `mcnfrm.inc`
- `mhrfrm.inc`
- `namtim.inc`
- `phasem.inc`
- `psrstm.inc`
- `rbiasm.inc`
- `skystm.inc`
- `stcrdm.inc`
- `sptcdm.inc`
- `wrkcomrs.inc`

## Arguments

- `imats`
- `qmat`
- `subscr`
- `key`
- `ippr`
- `iprnt`

## Calls

- [dtchck](dtchck)
- [ebcdi](ebcdi)
- [hdpni2](hdpni2)
- hdpni4
- hdpnr4
- hdpnr8
- [libcnd](libcnd)
- pagchk
- [suicid](suicid)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
