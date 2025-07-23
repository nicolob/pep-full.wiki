# `morffi`

**Type:** subroutine

**Defined in:** `morffi.f`

**Definition:** `subroutine MORFFI(n0)`

## Description

```fortran
Entry MORFFI2 calculates only corrections to the indirect terms in
the partials due to the dependence of the acceleration on the state
vector.  The direct contributions due to the dependence of the
figure-figure component of acceleration on parameter values is
done with one call to MORFFIP for each parameter.
```


## Included Files

- `globdefs.inc`
- `empcnd.inc`
- `harmor.inc`
- `intstf.inc`
- `mnrtlb.inc`
- `morcrd.inc`
- `morstf.inc`
- `nutces.inc`
- `param.inc`

## Arguments

- `n0`

## Calls

- [cross](cross)
- prodct
- to

## Called By

- ...

## Notes

- ...
