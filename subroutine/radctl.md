# `radctl`

**Type:** subroutine

**Defined in:** `radctl.f`

**Definition:** `subroutine RADCTL(idopob)`

## Description

```fortran
r. goldstein, april,1976
interpolations are now done by subroutines mntrp,emtrp,
pltrp, and sbtrp
polynomial extrapolations are done by dguess
```


```fortran
sept. 1976...a derivative of deldop(dldpbg).
this routine does receive site coordinate calculations
and other setup functions then transfers control to
one of several routines to continue calculations.
june 1978...converted to implicit real*8, fix call to radmn,
fixed interface to trp routines
```


```fortran
idopob = 0 when radctl first called for observation
idopob = 1 set in radctl for phase delay doppler observable
on first call of radctl
idopob =-1 set in radctl on second call (radctl called second
time only if idopob was set 1 on first call)
```


```fortran
dstf(1) =ctrecf=coordinate time at reception (fraction of day)
dstf(2) = longitude of subradar point (deg)
dstf(3) = latitude of subradar point (deg)
dstf(4) = time delay from receive to reflection (sec)
dstf(5) = longitude of observed spot away from subradar point
if spot name='&&&&' and nspot=0 (deg)
dstf(6) = latitude of observed spot away from subradar point
if spot name='&&&&' and nspot=0 (deg)
dstf(8) = round-trip topography at observed spot (light sec)
dstf(10)= fdev =1+fractional frequency offset from atomic
time for unit of time delay measurement
```


```fortran
nvel =0 positions determined
nvel =1 positions and velocities determined
nvel =2 positions, velocities and accelerations determined
nvel =3 position,velocity,acceleration and jerk determined
norm =0 normals to sites not determined
norm =1 normals to sites determined
norm =2 normals to site determined, and partials
determined for solid body tides even if
lsite(1-3)=0
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `difnct.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `plnhar.inc`
- `prpgat.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `idopob`

## Calls

- dguess
- diurnp
- etrp
- grdshp
- [harshp](harshp)
- mnreed
- of
- phdmve
- platmo
- [prcnut](prcnut)
- [radext](radext)
- [radgps](radgps)
- [radlnd](radlnd)
- radmn
- [radnrm](radnrm)
- radns
- radpl
- radpsr
- radsb
- [sdeldp](sdeldp)
- [sidtim](sidtim)
- [sitcor](sitcor)
- [sotrp](sotrp)
- [suicid](suicid)
- [timinc](timinc)
- to

## Called By

- ...

## Notes

- ...
