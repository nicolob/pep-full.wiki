# `rngmod`

**Type:** subroutine

**Defined in:** `rngmod.f`

**Definition:** `subroutine RNGMOD`

**Author:** goldstein

**Created:** March 1978

## Description

```fortran
r.b. goldstein  march 1978
this routine processes the range observation that is in
modulo form. it does the following:
a. demods the range observation
b. "fixes" the observed range based on the
assumption that it was in error by an integral
number of "subcodes"
the routine can do the above tasks a and b independently
```


```fortran
some variables use and their meaning:
cdlmax: equivalenced to relult(2). the maximum
codelength. the obs. range is given modulo this
value.
ict(25):alim=2**(-ict(25))
alim:    the smallest value of cdlmax for which demodding
is done (seconds).
ict(67):blim=2**(-abs(ict(67)))
if(ict(67).lt.0, use the predicted
residual instead of the current resid.
blim  : maximum allowed range residual (seconds).
```


```fortran
print out:
a. if no alteration to obs, no p/o
b. if alim>cdlen, no p/o
c. demod info: nrng, cdlmax,raw range
d. fix info: subcode, binary and decimal m, prefix resid.
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `ltrapx.inc`
- `obscrd.inc`

## Arguments

- _Not available._

## Calls

- suicid

## Called By

- ...

## Notes

- ...
