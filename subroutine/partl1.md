# `partl1`

**Type:** subroutine

**Defined in:** `partl1.f`

**Definition:** `subroutine PARTL1(kick)`

## Description

```fortran
kick =1 subroutine radar is calling program
kick =2 subroutine optic is calling program
kick =3 subroutine trnsit is calling program
kick =4 subroutine fermtr is calling program
partl calculates partial derivatives of observations with
respect to parameters to be adjusted
```


## Included Files

- `globdefs.inc`
- `atmos.inc`
- `comdateq.inc`
- `coord.inc`
- `difnct.inc`
- `emmips.inc`
- `empcnd.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `ltrap.inc`
- `mtrap.inc`
- `mnsprt.inc`
- `namtim.inc`
- `number.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `partcm.inc`
- `pemctl.inc`
- `radcrd.inc`
- `sbdta.inc`
- `scdta.inc`
- `tapdta.inc`
- `trnocc.inc`
- `yvect.inc`

## Arguments

- `kick`

## Calls

- cpartc
- cpartl
- emipt
- hpartl
- hpartm
- partvl
- pbdic
- pbdprm
- pcops
- pcopy
- phscrh
- [prtpr1](prtpr1)
- prtrel
- psrpar
- shppar
- shppr1
- spotpr
- suicid
- [trgpic](trgpic)

## Called By

- ...

## Notes

- ...
