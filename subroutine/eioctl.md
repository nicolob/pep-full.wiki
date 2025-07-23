# `eioctl`

**Type:** subroutine

**Defined in:** `eioctl.f`

**Definition:** `subroutine EIOCTL(icall,active,kick,kobj,f,eiocor)`

**Author:** r.king

**Created:** March 1978

## Description

```fortran
r.king      march 1978      subroutine eioctl
calculates the theoretical zenith delay of the earth's
ionosphere using a static model or input values of peak
electron density
```


```fortran
this code to be changed when old routines removed from pep
and new ionosphere parameters added.  stored quanties should
represent 1-way path delays and partl1 should compute observable
partials.
```


## Included Files

- `globdefs.inc`
- `coord.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `number.inc`
- `obscrd.inc`
- `param.inc`
- `prpgat.inc`
- `radcrd.inc`
- `yvect.inc`

## Arguments

- `icall`
- `active`
- `kick`
- `kobj`
- `f`
- `eiocor`

## Calls

- [diurn](diurn)
- obspag
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
