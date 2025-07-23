# `getsol`

**Type:** subroutine

**Defined in:** `getsol.f`

**Definition:** `subroutine GETSOL(jdobs)`

## Description

```fortran
the code compares the jd of the current observation with the
jd span of the solution currently in core to decide if a
readin of new solutions are required.  a readin of solutions is
always done the first time the routine is called.
```


## Included Files

- `fcntrl.inc`
- `filtda.inc`
- `filtim.inc`
- `inodta.inc`
- `rtside.inc`

## Arguments

- `jdobs`

## Calls

- suicid

## Called By

- ...

## Notes

- ...
