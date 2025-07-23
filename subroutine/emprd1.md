# `emprd1`

**Type:** subroutine

**Defined in:** `emprd1.f`

**Definition:** `subroutine EMPRD1(lice)`

## Description

```fortran
subroutine PLPNDX is generic and does not know what body is being
integrated, and so the control flags -31 to -36, indicating partials
w.r.t. the integrated body's ICs must be converted to a generic
notation as NPLNT*100 plus an offset of 1 to 6.
```


```fortran
look for partials needed for integration
partials of central body coordinates w.r.t. integrated body
also, if no tape is available and no elliptic approximations can be made,
we skip searching for needed partials
```


## Included Files

- `globdefs.inc`
- `bddtaint.inc`
- `emmips.inc`
- `fcntrl.inc`
- `funcon.inc`
- `intstf.inc`
- `metuna.inc`
- `morstf.inc`
- `namtim.inc`
- `param.inc`
- `plndta.inc`
- `tapdtplp.inc`
- `xprcom.inc`
- `yvectrd1.inc`
- `yvectplp.inc`

## Arguments

- `lice`

## Calls

- imitl
- plpndx
- rdptap
- suicid
- xxrd1

## Called By

- ...

## Notes

- ...
