# `plpcrd`

**Defined in:** `plpcrd.f`

**Created:** 1976 Sep

## Description

j.f.chandler - 1976 sep
revised 1977 feb
read in planet tape for partials during integration of satellite.
supply interpolated positions, velocities, and partials wrt the
initial conditions or other parameters of the central body's (or
a target body's) orbit
planet tape is read either forward or backward in time
also performs the same functions for embary in a moon integration
called by morfn or sbfn

entry point PLPCRD refers to the central body, implying kt=0
entry point PLPCRDT selects a body via kti, copied into kt

initial call from emprd1 or plprd1 to entry RDPTAP or RDPTAPT,
with the same distinctions of kt

arguments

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
