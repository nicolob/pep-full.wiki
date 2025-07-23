# `angot`

**Defined in:** `angot.f`

**Created:** 1975 Subroutin

## Description

T.Forni  November 1975 subroutine ANGOT
Special BCD site tape modified format of Mason's site tape
called by subroutine COMRIT if(JCT(45).ne.0)
Arecibo BCD site tape written on data set JCT(45).gt.0
Arecibo print out written on data set Jout in &NMLST1

JCT(45)= 0   Only td&dop regular print in radar
JCT(45)< 0   Also print out on data set JOUT (&NMLST1)
of ra&decl, az&el, td&dop for receive time of
td&dop.
JCT(45)> 0   Also Arecibo BCD site tape on data set JCT(45).

JCT(70)    packed bits controls for ANGOT
1 abbreviated print to JOUT in ANGOT if JCT(45).ne.0 (else verbose)
2 use mean equator/equinox of reference epoch (else true of date)
4 increase reference epoch by 50 yrs (else use default)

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
