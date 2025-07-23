# `adam`

**Type:** subroutine

**Defined in:** `adam.f`

**Definition:** `subroutine ADAM(ngo)`

## Description

```fortran
ngo=1 planet-asteroid integration (obsolete)
ngo=3 satellite-probe integration (called by subroutine planet)
ngo=4 n-body integration (called by subroutine planet)
ngo=5 earth rotation integration
ngo=7 planet rotation integration
ngo=8 moon orbit and rotation integration
```


```fortran
npredt = number of predictor terms
ncoret = number of corrector terms
neq    = number of equations
nh     = positive, step size is nh days
nh    <= zero, step size is 2**nh days
inthmx = positive, tabular interval is inthmx days
inthmx<= zero, tabular interval is 2**inthmx days
```


## Included Files

- `globdefs.inc`
- `adams.inc`
- `coeff.inc`
- `incon.inc`
- `inodta.inc`
- `nmstrt.inc`
- `output.inc`
- `stint.inc`

## Arguments

- `ngo`

## Calls

- bodout
- calcof
- corout
- ertout
- koutxpr
- morout
- ninstp
- output
- prtout
- sbout
- sr
- stornd
- suicid
- timrit
- timset
- xadd8
- xload8

## Called By

- ...

## Notes

- ...
