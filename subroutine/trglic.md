# `trglic`

**Type:** subroutine

**Defined in:** `trglic.f`

**Definition:** `subroutine TRGLIC(nkbb,kbb,onlyic)`

## Description

```fortran
subroutine trglic - j.f.chandler - 1980 oct
form partial derivative controls for target bodies
initial conditions plus (if onlyic is false) parameters
and harmonic coefficients, from integrated partials
indicated by kbb plus saved obslib partials (if any)
(based on  m.e.ash   subr. trgcnt)
```


```fortran
local pointers:
ll:  next unfinished in kbb
mm:  next uncopied old target body (1-mumtar)
lm:  next uncopied in mtbod (+mt.har)
ltt: last output to ltbod
lpp: next unchecked in lpl
ngo: indicates latest item from kbb: 1-nothing, 2-zonal,
3-tesseral cosine, 4-tesseral sine
```


## Included Files

- `globdefs.inc`
- `comdat.inc`
- `inodta.inc`
- `lcntrl.inc`
- `ltrapx.inc`
- `mtrapx.inc`
- `namtim.inc`
- `number.inc`
- `plnhar.inc`
- `scoef4.inc`

## Arguments

- `nkbb`
- `kbb`
- `onlyic`

## Calls

- [lvthar](lvthar)
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
