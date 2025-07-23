# `uscosu`

**Type:** subroutine

**Defined in:** `uscosu.f`

**Definition:** `subroutine USCOSU`

**Author:** euabnks

**Created:** April 1978

## Description

```fortran
r.b. goldstein, t.m. euabnks  april 1978
uscosu : use of corrections set up
called by prmred
applies jct(2) and checks its validity
breaks up jcal into jclone and jclten
```


```fortran
use of jcal
jcal is a vector set in the pep input stream
jcal (i) is a two digit number
each digit of jcal is independent of the other
the first (ones) digit of jcal(i) refers
to the calculation of corrections
the second (tens) digit of jcal(i) refers to the use of correction
first digit =
1 : do not calculate the ith correction
2 : use standard logic  for correction calculation
3 : calculate the correction
```


```fortran
second digit =
1 : do not use the ith correction
2 : use standard logic for correction use
3 : unconditionally use the correction
```


```fortran
note : if several corrections are unconditionally
used,meaningless corrections may result if
different approximations to the same correction
are applied together - - - -caveat emptor
```


```fortran
note : to use normal program logic on a
reduced set of corrections,use jcal(i) = 1#
to turn off the appropriate corrections
to use only certain corrections,and no other
use jcal(i) = 3# to unconditionally turn on corrections
if these corrections are not available,no corrections
are applied
```


```fortran
jct(2) is the jcal meta-default
if any digit of jcal = 0 then
that digit is replaced by the corresponding digit of jct(2)
this has to be done first
```


## Included Files

- `fcntrl.inc`
- `inodta.inc`
- `prpgat.inc`

## Arguments

- _Not available._

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
