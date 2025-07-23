# `comrit`

**Type:** subroutine

**Defined in:** `comrit.f`

**Definition:** `subroutine COMRIT(marta)`

## Description

```fortran
jct(45)= 0   only td&dop regular print in compar
jct(45)< 0   also print out of az&el, ra&decl for receive
times of td&dop   this done in angot
jct(45)> 0   also arecibo bcd site tape   this done in angot
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `eqnphs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `ltrapx.inc`
- `nutprc.inc`
- `obscrd.inc`
- `prpgat.inc`
- `sitcrd.inc`
- `zeroes.inc`

## Arguments

- `marta`

## Calls

- angot
- obspag

## Called By

- ...

## Notes

- ...
