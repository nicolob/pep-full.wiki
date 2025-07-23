# `ierstide`

**Defined in:** `ierstide.f`

**Created:** 1997

## Description


IERS computation routine for vector solid-body tides

Based on DEHANTTIDEINEL, ST1IDIU, ST1ISEM, and ST1L1 from the
International Earth Rotation and Reference Systems Service (IERS)
Conventions software collection.  The calculation is completely
reorganized to segregate the offsets by perturber, rather than by
type of term, and calculations are parametrized.  As such, this
routine is a functional alternative to VETIDE with almost the same
calling sequence, the differences being: instead of the local
acceleration of gravity at the site, this routine expects G*M and
mean radius, and it also expects both degree-2 and degree-3 Love
numbers.

NOTE: this routine contains some Earth-specific code that would have
to be generalized to allow it to be used for the Moon.

This subroutine calculates the tidal displacement due to the
perturbation of the sun or moon, given the position vectors
of the perturber (in inertial coordinates) and the earth site (in
corotating body-fixed coordinates) and the transformation
between body-fixed and inertial coordinates.

References:

Mathews, P. M., Dehant, V., and Gipson, J. M., 1997, ''Tidal station
displacements," J. Geophys. Res., 102(B9), pp. 20,469-20,477

Petit, G. and Luzum, B. (eds.), IERS Conventions (2010),
IERS Technical Note No. 36, BKG (2010)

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
