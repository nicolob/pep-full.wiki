# `angeq`

**Type:** subroutine

**Defined in:** `angeq.f`

**Definition:** `subroutine ANGEQ(kathy)`

## Description

```fortran
kathy= 1  photographic observation (topocentric without
elliptic aberration removed referred to the mean
equinox and equator of ref. epoch) (astrometric)
kathy= 2  photographic observation (topocentric with
all aberration removed referred to the mean
equinox and equator of ref. epoch) (astrographic)
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `coordxeq.inc`
- `coordoeq.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `jdfrequv.inc`
- `param.inc`
- `sbcom.inc`
- `yvect.inc`

## Arguments

- `kathy`

## Calls

- angvp
- [corchn](corchn)
- [eqpcor](eqpcor)
- [horizn](horizn)
- mntrp
- pltrp
- [sbtrp](sbtrp)
- skycor
- [spotcd](spotcd)
- spotcv
- [suicid](suicid)
- [timinc](timinc)

## Called By

- ...

## Notes

- ...
