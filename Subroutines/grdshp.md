# `grdshp`

**Defined in:** `grdshp.f`

## Description


subroutine grdshp  r.b. goldstein and s. brody  feb 78
planet altitude grid for topography - local shape model
grdshp called from radpl if nshp=2
altitude at subradar point is determined by a 4 point int-
erpolation scheme using the grid of altitudes stored in
/shphar/. planetary flattening at the observation latitude
is also taken into account. the radar time delay (tmdly)
is then increased or decreased accordingly and returned. (see
bodred for shape model explanation).

also compute partials at entry point grdpar which is
called from shppar

## Included Files

_None._

## Arguments

- ...

## Calls

- ...

## Called By

- ...

## Notes

- ...
