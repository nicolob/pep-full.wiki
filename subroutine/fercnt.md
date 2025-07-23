# `fercnt`

**Type:** subroutine

**Defined in:** `fercnt.f`

**Definition:** `subroutine FERCNT(nrvfrq)`

**Author:** king

**Created:** March 1978

## Description

```fortran
r. king   march 1978  subroutine fercnt
calculate quantities used in forming counted-cycle
vlbi observables.  replaces code formerly in sub-
routine mnterf
```


```fortran
reslts(i) is n-count from site i at beginning of count
interval (last included observation)
reslt1(i) is n-count saved for next observation
if observation kept, reslts set = reslt1 in fermtr
reslt1 always written on iabs2
```


```fortran
rbsx(1) or eqnx(1), representing initial sampling error, are
now added to difnct at each observation in ferctl rather than
subtracted once at the initial epoch in fercnt
if observable is phase, subtract integer value at initial point
```


## Included Files

- `globdefs.inc`
- `coord.inc`
- `difnct.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `ltrapobs.inc`
- `number.inc`
- `obscrd.inc`

## Arguments

- `nrvfrq`

## Calls

- ferfrq
- suicid

## Called By

- ...

## Notes

- ...
