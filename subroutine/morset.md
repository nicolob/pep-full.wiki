# `morset`

**Type:** subroutine

**Defined in:** `morset.f`

**Definition:** `subroutine MORSET(neqns)`

**Author:** r.cappallo

**Created:** July 1977

## Description

```fortran
r.king and r.cappallo   july 1977   subroutine morset
setup computations for simultaneous integration of lunar orbit
and rotation.  based on subroutines monset (m.ash, april 67) and
mrtset (king/cappallo, aug 72/may 76).
```


## Included Files

- `globdefs.inc`
- `adams.inc`
- `bddtaint.inc`
- `ellips.inc`
- `emmips.inc`
- `empcnd.inc`
- `ethhar.inc`
- `funcon.inc`
- `incon.inc`
- `inodta.inc`
- `intstf.inc`
- `harmor.inc`
- `metuna.inc`
- `monhar.inc`
- `morstf.inc`
- `namtim.inc`
- `nmstrt.inc`
- `orblun.inc`
- `param.inc`
- `plndta.inc`
- `prtcod.inc`
- `rstart.inc`
- `stint.inc`
- `xprcom.inc`

## Arguments

- `neqns`

## Calls

- cross
- elipt
- emprd1
- initl
- lunorb
- lunset
- morhed
- morpar
- pagchk
- plpcrd
- prtcrd
- prtrd1
- restrt
- sj2set
- suicid
- timrit
- zfill

## Called By

- ...

## Notes

- ...
