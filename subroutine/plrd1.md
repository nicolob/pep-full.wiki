# `plrd1`

**Type:** subroutine

**Defined in:** `plrd1.f`

**Definition:** `subroutine PLRD1(lice)`

**Author:** m.e.ash

**Created:** March 1967

## Description

```fortran
m.e.ash   march 1967    subroutine plrd1
reference to s-body tape added 1977 jul - j.f.chandler
first five records of planet tape are read
also set up planet shape quantities
```


```fortran
decide if psi0,i0 or alpha0,delta0 needs to be calculated.
this was done in bodred, but needs to be done again if
iterating and changing parameter values.  warning -- if i0
and psi0 are being adjusted, new r.a. and dec. will be
calculated.  this means that you cannot iterate if adjusting
i0,psi0 simultaneously with r.a. and dec.
```


## Included Files

- `globdefs.inc`
- `comdateq.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `funcon.inc`
- `lcntrl.inc`
- `namtim.inc`
- `number.inc`
- `param.inc`
- `pemctl.inc`
- `plnhar.inc`
- `rotcom.inc`
- `scoef4.inc`
- `shpcom.inc`
- `shphar.inc`
- `tapdta.inc`
- `trpcom.inc`
- `yvectrd1.inc`

## Arguments

- `lice`

## Calls

- flats
- imitl
- plred1
- qset
- rochng
- rotset
- suicid
- xxrd1
- xxrdbd
- xxrdck

## Called By

- ...

## Notes

- ...
