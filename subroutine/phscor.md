# `phscor`

**Type:** subroutine

**Defined in:** `phscor.f`

**Definition:** `subroutine PHSCOR(ibsi,xni,xa,xb,rhai,rhbi)`

## Description

```fortran
Compute approximate effect of solar phase angle on apparent position
of occulted or eclipsed body in mutual event.  Correction is applied
to that body's position.  The correction is fr*rhb*(1-cos(alpha)),
where fr is about .5 (fr depends just on the projected minimum
separation and the radius of the other body).
```


```fortran
ibsi=    index of obscured body coordinates in xscs (saved as ibs)
xni=     vector from earth observer to that body (saved as xn)
and xn(4),xn(5) are the distance squared and distance
xa,xb=   vectors from proper center to obscurer, obscured
rhai,rhbi=respective radii (saved as rha,rhb)
```


```fortran
make corrections to partials of obscured body
called from cpartc
derpl and dersc contain partials of observed and other body,
respectively (or else garbage to be ignored).
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `partcm.inc`
- `trnocc.inc`

## Arguments

- `ibsi`
- `xni`
- `xa`
- `xb`
- `rhai`
- `rhbi`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
