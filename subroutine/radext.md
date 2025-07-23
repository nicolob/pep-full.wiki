# `radext`

**Type:** subroutine

**Defined in:** `radext.f`

**Definition:** `subroutine RADEXT(nvel,norm)`

## Description

```fortran
xslcns(1-6,j) = position and velocity (not used) of the center
of mass of the solar system relative to the sun
at receive time (j=1), reflection time (j=2)
and send time (j=3)
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `ltrapobs.inc`
- `mnsprt.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `plnhar.inc`
- `sitcrd.inc`
- `spqind.inc`
- `yvect.inc`

## Arguments

- `nvel`
- `norm`

## Calls

- cntocc
- dguess
- etrp
- grdshp
- harshp
- horizn
- obspag
- pltrp
- prodct
- radrel
- [sitcor](sitcor)
- sitvel
- sotrp
- [spotcd](spotcd)
- spotcv
- suicid
- [timinc](timinc)
- tsav
- uvectr
- [vlrtrd](vlrtrd)

## Called By

- ...

## Notes

- ...
