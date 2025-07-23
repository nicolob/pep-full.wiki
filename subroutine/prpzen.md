# `prpzen`

**Type:** subroutine

**Defined in:** `prpzen.f`

**Definition:** `subroutine PRPZEN(kobj)`

## Description

```fortran
ict(24)= -1 print out all elevation angles
=  0 do not print out all elevation angles
= n  print out only elevation angles < n degrees
= negative, ne.-1, test uses abs(n)
```


## Included Files

- `coord.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `number.inc`
- `obscrd.inc`
- `prpgat.inc`
- `radcrd.inc`
- `sitcrd.inc`

## Arguments

- `kobj`

## Calls

- obspag
- [zenang](zenang)

## Called By

- ...

## Notes

- ...
