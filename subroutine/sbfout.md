# `sbfout`

**Type:** subroutine

**Defined in:** `sbfout.f`

**Definition:** `subroutine SBFOUT(ovrlap,icall)`

## Description

```fortran
subroutine sbfout
output routine for satellite-probe numerical integration
paul macneil  nov.  1977
modification of:
becker/ash   oct. 1968   subroutine sbout
includes iteration with kalman filter (pm, nov., 1977)
nordsieck vtp output oddities corrected pm,dec.,1977
```


```fortran
third end point written out, first point of next span
(if any) ready to be written during next entry, write
header/trailer
find new (next) times
```


## Included Files

- `globdefs.inc`
- `adams.inc`
- `dumdum.inc`
- `ellips.inc`
- `fcntrl.inc`
- `filtim.inc`
- `filtds.inc`
- `funcon.inc`
- `incon.inc`
- `inodta.inc`
- `intstf.inc`
- `lothrf.inc`
- `nmstrt.inc`
- `output.inc`
- `param.inc`
- `petuna.inc`
- `rstart.inc`
- `sbstuf.inc`
- `sscon.inc`
- `stbtst.inc`
- `stint.inc`
- `zeroes.inc`

## Arguments

- `ovrlap`
- `icall`

## Calls

- ebcdix
- [ecrout](ecrout)
- [elipt](elipt)
- jlipt
- [jnitl](jnitl)
- newpgs
- newpgt
- [sbexp](sbexp)
- sbexps
- sbexpt
- [sbrset](sbrset)
- suicid
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
