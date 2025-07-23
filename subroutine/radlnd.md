# `radlnd`

**Type:** subroutine

**Defined in:** `radlnd.f`

**Definition:** `subroutine RADLND(nvel,norm,npath,idopob)`

## Description

```fortran
r. goldstein     april, 1976
interpolations are now done by calls to mntrp,emtrp,
pltrp, and sbtrp.
polynomial extrapolations are now done by dguess
```


```fortran
sept. 1976..a derivative of sbdldp (sbbg)
this routine handles planetary landers only
ncodf.eq.2       nspot.gt.0
oct. 1976....large sections of code replaced by calls to
subroutines propco, phadop, and radrel
june 1978...converted to implicit real*8,
fixed interface to trp routines
```


```fortran
xslcns(1-6,j) = position and velocity (not used) of the center
of mass of the solar system relative to the sun
at receive time (j=1), reflection time (j=2)
and send time (j=3)
```


```fortran
correct for propagation effects by calling propco
set ipct as follows:
-2: first leg of phase delay doppler
-1: second leg of phase delay doppler
1: time delay
```


```fortran
there are three possible doppler observables:
lopler=-1  observable is phase
lopler= 0  observable is averaged integrated frequency (jpl)
lopler= 1  observable is instantaneous frequency
lopler=0 has been removed from the code and has been gone
since before 1975.
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `eqnphs.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `prpgat.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `nvel`
- `norm`
- `npath`
- `idopob`

## Calls

- cntocc
- dguess
- etrp
- [horizn](horizn)
- [phadop](phadop)
- pltrp
- propco
- radrel
- [sitcor](sitcor)
- sitvel
- [sotrp](sotrp)
- [spotcd](spotcd)
- spotcv
- [suicid](suicid)
- sunocc
- [timinc](timinc)
- tsav
- [uvectr](uvectr)
- [vlrtrd](vlrtrd)

## Called By

- ...

## Notes

- ...
