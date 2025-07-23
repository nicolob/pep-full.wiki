# `dcrfrm`

**Type:** subroutine

**Defined in:** `dcrfrm.f`

**Definition:** `subroutine DCRFRM(imats, b, lenb, iptr, jptrc, jptrd)`

**Author:** j.f.chandler

**Created:** August 1986

## Description

```fortran
j.f.chandler  aug 1986   subroutine dcrfrm
routine for loading d-inv*f matrix from ppr nrmeqs
notation:
'mparam': saved parameter set, composed of 'ncparm' interesting
and 'ndparm' uninteresting parameters
'nparam': current parameter set; some overlap with 'mparam', 'ncparm',
and 'ndparm'.  the latter intersections are 'ncr' and 'ndr'
```


```fortran
at this point:
icrest(1-ncparm) --> mparam
idrest(1-ndparm) --> mparam
iptr(1-mparam) --> nparam
```


```fortran
now get ptrs from 'ncparm', 'ndparm', 'nparam' to 'ncr','ndr'
icrest(1-ncparm) --> ncr
idrest(1-ndparm) --> ndr
jptrc(1-nparam) --> ncr
jptrd(1-nparam) --> ndr
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `iptrst.inc`
- `mcnfrm.inc`
- `restor.inc`
- `rtsidesl.inc`

## Arguments

- `imats`
- `b`
- `lenb`
- `iptr`
- `jptrc`
- `jptrd`

## Calls

- bskip
- frmhed
- frmmve
- qread
- suicid
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
