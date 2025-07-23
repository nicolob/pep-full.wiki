# `radnrm`

**Type:** subroutine

**Defined in:** `radnrm.f`

**Definition:** `subroutine RADNRM`

**Author:** goldstein

**Created:** May 1978

## Description

```fortran
r.b. goldstein  may 1978
routine to compute the jpl normal point pseudo observable.
this observable is the round trip time delay from the
center of mass of the earth to the center of mass
of a planet, where all object positions are to be
evaluated at time=ctrec
the time tag is given as ctrec
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `coord.inc`
- `eqnphs.inc`
- `ltrapobs.inc`
- `number.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `param.inc`
- `pqind.inc`
- `prpgat.inc`
- `sbcom.inc`
- `sitcrd.inc`
- `yvect.inc`

## Arguments

- _Not available._

## Calls

- etrp
- pltrp
- propco
- radrel
- [sbtrp](sbtrp)
- uvectr
- [vlrtrd](vlrtrd)
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
