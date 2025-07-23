# `stangl`

**Type:** subroutine

**Defined in:** `stangl.f`

**Definition:** `subroutine STANGL(xsun)`

**Author:** ash

**Created:** June 1970

## Description

```fortran
m.e. ash  june 1970   subroutine stangl
calculate theoretical value of look angle
observation of one satellite by another (both with same
central body)
```


```fortran
ves should be incremented by velocity of earth relative to sun
for sun observations and relative to center of mass of solar
system for star observations if look angles are being calculated
for comparison with observations made in satellite based
inertial refernce frame, rather than for comparison with
observations against the star background with reduction using
a comparison star catalogue as is implicitely assumed here
```


```fortran
correct for aberration due to movement of observing satellit
for sun observation must increment xscsun(4-6) with velocity of
earth relative to sun  $ no, because of light time correction
for star observation must increment xscsun(4-6) with velocity of
earth relative to center of mass of solar system
however, this accuracy (20 arc sec) not needed in earth oriented
frame look angle observations since the attitude control of
the satellite is not that accurate
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `sbcom.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `xsun`

## Calls

- cntocc
- [cross](cross)
- etrp
- [menmon](menmon)
- mensun
- mntrp
- pltrp
- [preces](preces)
- [sbtrp](sbtrp)
- [sctrp](sctrp)
- [spotcd](spotcd)
- spotcv
- [suicid](suicid)
- [timinc](timinc)

## Called By

- ...

## Notes

- ...
