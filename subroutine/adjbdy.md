# `adjbdy`

**Type:** subroutine

**Defined in:** `adjbdy.f`

**Definition:** `subroutine ADJBDY(lbdy,conbdy,fctbdy,wrds,wrdl1,wrdl2,name,`

## Description

```fortran
quantities set up in adjust
lbdy  = control constants for least squares adjustment
conbdy= initial conditions, constants for body
wrdl1 = one of char*4 'LEM(' , 'LMN(' , 'LPL('
wrdl2 = one of char*4  ', 1)' , ', 2)' , ETC ',16)' , ')   '
fctbdy= conversion factors
char*8 wrds/'a   (km)e       inc (dg)  etc'/
name  = eight character planet name
nplnt = planet number
jd0   = initial times
nbdy  = number of parameters to be printed
```


## Included Files

- `globdefs.inc`
- `adjstf.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`

## Arguments

- _Not available._

## Calls

- adjast
- linchk

## Called By

- ...

## Notes

- ...
