# `radns`

**Defined in:** `radns.f`

**Created:** 1976

## Description

r. goldstein     april, 1976
interpolations are now done by calls to mntrp,emtrp,
pltrp, and sbtrp.
polynomial extrapolations are now done by dguess

sept. 1976...derivative of sbdldp (sbbg)
this routine handles radar to a natural satellite of a
planet other than the earth or to a spacecraft treated as
a natural satellite
required flags:
ncodf=1, nspot=0, klanb.gt.0
oct. 1976...large sections of code replaced by calls to
subroutines propco and radrel
may 1978... converted to implicit real*8  and unit vector code
made compatible with rest of 'new code'

this subroutine is called by radctl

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
