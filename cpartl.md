# `cpartl`

**Defined in:** `cpartl.f`

**Created:** 1969

## Description

m.e.ash    july 1969    subroutine cpartl
interpolate for partials of coordinates from tape and calculate
partial of observations
itype indicates which body's partials to compute:
1-em, 2-mn, 3-pl, 4-sb, 5-sc, 6-pr, 7-er
11-19 are the planets' contributions to the SSBC offset
ngo = 1 calculate partial of coordinates only
ngo = 2 calculate partial of observation as well as partial
of coordinates
ngo = 3 calculate partial of coordinates only, but combine
the various contributions in DEREM, except when kick=3
kick= 1 radar or radio tracking observation
kick= 2 optical observation
kick= 3 transit or occultation observation
kick= 4 interferometer or pulsar observation

array dimensions

## Included Files

- `globdefs.inc`

## Arguments

- ...

## Calls

- ...

## Called By

- ...

## Notes

- ...
