# `errtot`

**Type:** subroutine

**Defined in:** `errtot.f`

**Definition:** `subroutine ERRTOT(ncodg)`

## Description

```fortran
nit(1) = page number at start of processing all observations
nit(2) = page number at start of processing of observations
of type ncodg made of body aplnt(klam)
nit(3) = number of processed records for all observations
nit(4) = number of non-processed records for all
observations
nit(5) = number of processed records for observations
of type ncodg made of body aplnt(klam)
nit(6) = number of non-processed records for observations
of type ncodg made of body aplnt(klam)
nit(7) = number of measurements deleted in least squares
and error analysis for all observations
nit(8) = number of measurements included in least squares
and error analysis for all observations
nit(9) = number of 1st measurements deleted in least squares
and error analysis for observations
of type ncodg made of body aplnt(klam)
nit(10)= number of 2nd measurements deleted in least squares
and error analysis for observations
of type ncodg made of body aplnt(klam)
nit(11)=number of 1st measurements included in least squares
and error analysis for observations
of type ncodg made of body aplnt(klam)
nit(12)=number of 2nd measurements included in least squares
and error analysis for observations
of type ncodg made of body aplnt(klam)
nit(13)= real timer at start of processing all observations
nit(14)= task timer at start of processing all observations
nit(15)= real timer at start of processing observations
of type ncodg made of body aplnt(klam)
nit(16)= task timer at start of processing observations
of type ncodg made of body aplnt(klam)
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `fcntrl.inc`
- `inodta.inc`
- `obscrd.inc`
- `obstuf.inc`
- `statsrad.inc`
- `timstf.inc`

## Arguments

- `ncodg`

## Calls

- pagchk
- timrtc

## Called By

- ...

## Notes

- ...
