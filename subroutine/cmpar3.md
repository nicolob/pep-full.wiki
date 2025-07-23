# `cmpar3`

**Type:** subroutine

**Defined in:** `cmpar3.f`

**Definition:** `subroutine CMPAR3(mocpar, jtape)`

## Description

```fortran
*  start=200
read first five records of planet tape if it is in a rewound
state and observed body is not moon or sun, so that it is
in fact planet nplnt(klan) or nplnt(klanb) with nplnt(klan)
as central body
```


```fortran
tentatively using this planet for partial derivatives
two possible criteria: (1) this planet's ICs are to be estimated, or
(2) this is a giant planet, and any solar-system parameter or
planet orbital element is to be estimated
case (1) is a traditional target body. case (2) must now also be one
```


## Included Files

- `globdefs.inc`
- `bdctrl.inc`
- `comdateq.inc`
- `coord.inc`
- `empcnd.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `lcntrl.inc`
- `mnsprt.inc`
- `ltrapx.inc`
- `mtrapx.inc`
- `namtim.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `kobequiv.inc`
- `obstap.inc`
- `pemctl.inc`
- `plndta.inc`
- `rotdta.inc`
- `rtrdvl.inc`
- `sbdta.inc`
- `sitcrd.inc`
- `skymap.inc`
- `spqind.inc`
- `stats.inc`
- `tapdta.inc`
- `zeroes.inc`

## Arguments

- `mocpar`
- `jtape`

## Calls

- b2rd1
- bdrd1
- emrd1
- flurd1
- [hocred](hocred)
- lvtbdy
- mnrd1
- [newpg](newpg)
- pexlic
- [plcms](plcms)
- plrd1
- prpzro
- rtrd1
- sbrd1
- scrd1
- shpcnt
- ssbrd1
- to
- trgcnt
- trpnit
- ut1rd1
- wobrd1
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
