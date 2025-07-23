# `angmer`

**Type:** subroutine

**Defined in:** `angmer.f`

**Definition:** `subroutine ANGMER(kathy)`

## Description

```fortran
kathy=-1  azimuth,elevation observation (topocentric)
kathy= 0  meridian circle observation (geocentric referred
to true equinox and equator of date)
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
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `jdfrequv.inc`
- `param.inc`
- `sbcom.inc`
- `sitcrd.inc`
- `yvect.inc`

## Arguments

- `kathy`

## Calls

- angvp
- corchn
- [emtrp](emtrp)
- [eqpcor](eqpcor)
- lmbcor
- mntrp
- pltrp
- [prcnut](prcnut)
- [sbtrp](sbtrp)
- skycor
- suicid
- timinc

## Called By

- ...

## Notes

- ...
