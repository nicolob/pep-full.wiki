# `fersb`

**Type:** subroutine

**Defined in:** `fersb.f`

**Definition:** `subroutine FERSB(nvel,norm,npath,kspt)`

**Author:** r.king/s.gourevitch

**Created:** June 1977

## Description

```fortran
r.king/s.gourevitch  june 1977   subroutine fersb
calculate vlbi observables for probes and spots not in cis-lunar
space. this is a revised version of old pep subroutine sbterf,
written by g.slater/r.cappallo/r.king  jul 72  - aug 74
this routine computes delay and delay rate vlbi observables
for probes and spots not in cis-lunar space.
```


```fortran
nvel= 0  positions only calculated
= 1  positon and velocity calculated
norm= 0  no site normals calculated
= 1  site normals calulated
npath=1  for a counted cycle observable, fersb is
called at the beginning of the interval
=2  fersb is called at the end of the interval
kspt= 1  only one observed probe for fersb to calculate
= 2  two observed probes for fersb to calculate;
do both on single call and return kspt=1
```


```fortran
xslcns(1-6,j)= position and velocity (not used) of center
of mass of the solar system relative to the sun
1= receive time for site 1
2= send time for site 1
3= receive time for site 2
4= send time for site 2(same as for site 1 if conven-
tional vlbi observable, but may be different for
n-count observable)
this convention makes the times analogous to those used
in the radar routines
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `difnct.inc`
- `fcntrl.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `radcrd.inc`
- `sbcom.inc`
- `scdta.inc`
- `sitcrd.inc`
- `yvect.inc`

## Arguments

- `nvel`
- `norm`
- `npath`
- `kspt`

## Calls

- and
- cntocc
- dguess
- etrp
- horizn
- pltrp
- pvbus
- pvbusv
- [pvcrd](pvcrd)
- pvcrdv
- [sbtrp](sbtrp)
- [sctrp](sctrp)
- [sitcor](sitcor)
- sitvel
- sotrp
- [spotcd](spotcd)
- spotcv
- suicid
- [timinc](timinc)
- tsav
- uvectr

## Called By

- ...

## Notes

- ...
