# `perdta`

**Type:** subroutine

**Defined in:** `perdta.f`

**Definition:** `subroutine PERDTA(in0)`

## Description

```fortran
setup /inodta/
in to be determined from typewriter or card reader input (later)
in =5    setup in subroutine prmred
in0=98   setup in subroutine prmred or read from title card
iout =6  setup in subroutine prmred
```


```fortran
ihc215, ihc221 - ihc225  set to unlimited allowable errors.
in subroutine prntot the program is stopped if any errors occured
(unlimited allowed to this point to catch all input errors). if no
such errors, errset called to set number of allowed errors to none
and program continues.
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `inodta.inc`
- `maxmt0dt.inc`
- `obsdta.inc`
- `plndta.inc`

## Arguments

- `in0`

## Calls

- errset

## Called By

- ...

## Notes

- ...
