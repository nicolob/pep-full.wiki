# `pnitl`

**Defined in:** `pnitl.f`

**Created:** 1984 August

## Description

pnitl - j.f.chandler - 1984 august
based on subroutine sate from duxbury and callahan 1982
compute position of satellite using precessing elliptic
elements in standard frame

setup is performed by calling pnitl:
arguments
icnd1 type of initial conditions (should be 1, for longitudes)
cond1 initial conditions (ignoring precession and inclination to the
laplacian plane)
cond2 inclination to laplacian plane, angle rates, etc.
setp  array to be filled with setup quantities

evaluation is performed by calling plipt:
dt    time from initial epoch in days
x     returned array of position or velocity
ic    indicator: 0 -> position, -1 -> velocity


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
