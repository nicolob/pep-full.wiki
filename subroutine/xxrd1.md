# `xxrd1`

**Type:** subroutine

**Defined in:** `xxrd1.f`

**Definition:** `subroutine XXRD1(lice, npxx, itpxx, klxx, jdxx1, jdxx2, iparx,`

## Description

```fortran
lice =0 printout of data on first two records of planet tape
lice =1 no such printout
npxx =  planet number to be read
itpxx=  input integration data set
klxx =  index into iplnt, nplnt, etc. of desired body
jdxx1=  start date of integration
iparx=  number of partials on tape
maxxx=  maximum allowed partials
intxx=  integration step size indicator
idirxx= time direction on tape
kxx  =  integration partial controls
xintx=  tabular interval
frxx =  fractions for jdxx1 and jdxx2
nkixx=  number of partials integration controls 'kixx'
kixx =  partials integration controls
lparx=  returned number of i.c. partials + 1
jdsw =  flag, 1=> overwrite jdpl0(klxx) from tape, 0=> do not
```


## Included Files

- `globdefs.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `inodta.inc`
- `lcntrl.inc`
- `namtim.inc`
- `yvectrd1.inc`

## Arguments

- _Not available._

## Calls

- [ebcdi](ebcdi)
- [kp2ki](kp2ki)
- [newpg](newpg)
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
