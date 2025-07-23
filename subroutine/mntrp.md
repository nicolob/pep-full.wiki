# `mntrp`

**Type:** subroutine

**Defined in:** `mntrp.f`

**Definition:** `subroutine MNTRP(idumm,jdt,frt,nvel,lcntl,ipi)`

## Description

```fortran
mntrp - dec. 1975 - r. goldstein
velocities from numerical differentiation added  (nvel= -1)
by j.f.chandler, 1977 may
this is a control routine for interpolating the moon from its
integration tape (or n-body tape)
```


```fortran
idumm     ignored
jdt       integer value of the coord. time of the desired pt
frt       fractional part of the coordinate time of the point
nvel  = 0 positions determined
1 velocities determined
-1 velocities determined from position y-vectors
lcntl = 0 use results of last call if possible
1 do not use results (must recalculate y vectors)
-1 use old results only if jd.fract is in same tab pt.
ip    = 1 use recieve arrays
ip    = 2 use send arrays
output is put in the xm(1-6,ip) vector
```


```fortran
ignore extra term in velocity (has order of rate)
anyway, not guaranteed to have position here
if(nvel.eq.0) go to 990
call prodct(dgdprc,xm(1,ip),xmt,3,3,1)
do 130 i=1,3
130 xm(i+3,ip)=xm(i+3,ip)+mcond(12)*xmt(i)
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `empcnd.inc`
- `param.inc`
- `pqind.inc`
- `tapdta.inc`
- `tapdtm.inc`
- `yvect.inc`

## Arguments

- `idumm`
- `jdt`
- `frt`
- `nvel`
- `lcntl`
- `ipi`

## Calls

- [evtrp](evtrp)
- if
- [prodct](prodct)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
