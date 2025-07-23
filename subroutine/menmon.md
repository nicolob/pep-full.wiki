# `menmon`

**Type:** subroutine

**Defined in:** `menmon.f`

**Definition:** `subroutine MENMON(jd, fract, ylun, nn)`

## Description

```fortran
jd = julian day number (jed of noon on given day)
fract= fraction of day from midnight
nn = 0 position determined
nn = 1 position,velocity determined
ylun(i),i=1,6 position,velocity in mean lunar orbit
referrred to mean equinox and equator of
reference epoch (output)
```


```fortran
determination of AA matrix (transformation matrix from
coordinates referred to the mean equinox and ecliptic of
date to those referred to the mean equinox and equator
of reference epoch)
```


## Included Files

- `aacoff.inc`
- `fcntrl.inc`
- `funcon.inc`

## Arguments

- `jd`
- `fract`
- `ylun`
- `nn`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
