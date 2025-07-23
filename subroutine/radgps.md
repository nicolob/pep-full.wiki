# `radgps`

**Type:** subroutine

**Defined in:** `radgps.f`

**Definition:** `subroutine RADGPS(nvel,norm,npath,idopob)`

**Author:** r.w.king

**Created:** October 1981

## Description

```fortran
r.w.king  oct 1981  subroutine radgps
calculation of one-way time delay and doppler shift for
observations of earth satellites with speed of light assumed
infinite (no falsi iteration required)
```


```fortran
correct for propagation effects
set up ipct as follows:
-2: 1st leg of phase delay doppler
-1: 2nd leg of phase delay doppler
1: time delay
```


```fortran
there are three possible doppler observables:
lopler=-1  observable is phase
lopler= 0  observable is averaged integrated frequency (jpl)
(no longer implemented)
lopler= 1  observable is instantaneous frequency
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `plnhar.inc`
- `prpgat.inc`
- `sbcom.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `nvel`
- `norm`
- `npath`
- `idopob`

## Calls

- [emtrp](emtrp)
- etide
- etrp
- for
- horizn
- mntrp
- [phadop](phadop)
- propco
- radrel
- [sbtrp](sbtrp)
- sotrp
- tsav
- uvectr
- [vlrtrd](vlrtrd)

## Called By

- ...

## Notes

- ...
