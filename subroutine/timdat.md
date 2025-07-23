# `timdat`

**Type:** subroutine

**Defined in:** `timdat.f`

**Definition:** `subroutine TIMDAT(date)`

## Description

```fortran
Dat1  = packed date for this reading and setting.
Ireal1= real time (binary integer centiseconds) for this call.
Constrained to increase by at least 1 on each call.
Itask = increment of task interval timer counted from when TIMDAT was
previously called (units of centiseconds).
Idayr = day of year in a format (only calculated if date(1)
has value 0 when sent to subroutine timdat).
```


## Included Files

- `timstf.inc`

## Arguments

- `date`

## Calls

- idate
- itime

## Called By

- [PEPMAIN](pepmain)

## Notes

- ...
