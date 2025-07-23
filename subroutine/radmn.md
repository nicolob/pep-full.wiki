# `radmn`

**Type:** subroutine

**Defined in:** `radmn.f`

**Definition:** `subroutine RADMN(nvel, norm, npath, idopob)`

**Author:** king

**Created:** June 1977

## Description

```fortran
king  june 1977  subroutine radmn
cleaned up by j.f.chandler - 1978 june
calculation of time delay and doppler shift for observations
of the moon or of artificial space probes in cislunar space with
central body either the earth or moon or of spots on the moon.
this is a revised version of old pep subroutine mdeldp written
written and modified by ash/slade/becker/king  oct 67 - jun 75
ncodf=1 radar or laser ranging observable
ncodf=2 radio tracking observable
ncodf=19 doppler count observable for les-8/9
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

- cntocc
- dguess
- efgout
- [emtrp](emtrp)
- etide
- etrp
- flured
- [horizn](horizn)
- [mnspt](mnspt)
- mnsptv
- mntrp
- [mtide](mtide)
- [phadop](phadop)
- propco
- radrel
- [sbtrp](sbtrp)
- [sitcor](sitcor)
- [sotrp](sotrp)
- sunhor
- sunhrsp
- [timinc](timinc)
- tsav
- [uvectr](uvectr)
- [vlrtrd](vlrtrd)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
