# `eatzdl`

**Type:** subroutine

**Defined in:** `eatzdl.f`

**Definition:** `subroutine EATZDL(active,wetz,dryz)`

**Author:** r.king

**Created:** March 1978

## Description

```fortran
r.king      march 1978      subroutine eatzdl
calculate the theoretical zenith delay of the earth's
atmosphere using input meterological data or monthly
average values for the observing site(s)
```


```fortran
read in meterological data from save vector
units of temp, pressure, and relative humidity are deg kelvin,
millibar, and fraction of unity
if there are no values for the pressure and temperature on the
obslib tape,dummy values must be made up
```


## Included Files

- `globdefs.inc`
- `fcntrl.inc`
- `inodta.inc`
- `number.inc`
- `obscrd.inc`
- `param.inc`
- `sitcrd.inc`

## Arguments

- `active`
- `wetz`
- `dryz`

## Calls

- [atm](atm)
- eatzmp

## Called By

- ...

## Notes

- ...
