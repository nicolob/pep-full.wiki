# `angctl`

**Type:** subroutine

**Defined in:** `angctl.f`

**Definition:** `subroutine ANGCTL(kathy)`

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
- `fcntrl.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `jdfrequv.inc`
- `param.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `kathy`

## Calls

- angaz
- [angdif](angdif)
- angeq
- angmer
- appropriate
- [emtrp](emtrp)
- mnreed
- mntrp
- platmo
- [prcnut](prcnut)
- sidtim
- [sitcor](sitcor)
- timinc

## Called By

- ...

## Notes

- ...
