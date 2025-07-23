# `lmbcor`

**Type:** subroutine

**Defined in:** `lmbcor.f`

**Definition:** `subroutine LMBCOR(alphat,deltat)`

## Description

```fortran
make limb corr.  to theoretical value of meridian circle obs.
specialized for corrections to  r. a., dec. of center observed
when the limb is on the meridian. the declination  code is then
without value and if the corresponding r.a. code is not available
as in the greenwich series which have r.a. and dec. separate,
then trial and error  for dec. correction is the only solution.
```


```fortran
x(.,1) =coordinates of moon relative to earth (retarded time
if moon the observed body, in which case there is
no velocity)
x(.,2) =coordinates of sun relative to earth (velocity
vice-versa)
x(.,3) =coordinates of planet relative to earth at retarded
time (no velocity)
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `empcnd.inc`
- `funcon.inc`
- `ltrapx.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `sitcrd.inc`

## Arguments

- `alphat`
- `deltat`

## Calls

- corchn

## Called By

- ...

## Notes

- ...
