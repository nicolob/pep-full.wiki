# `prntot`

**Type:** subroutine

**Defined in:** `prntot.f`

**Definition:** `subroutine PRNTOT(noprnt,iseq,nstop)`

**Author:** ash/forni

**Created:** October 1966

## Revision History

- revised oct 1969   march 1970  may 1973

## Description

```fortran
ash/forni  october 1966    subroutine prntot
revised oct 1969   march 1970  may 1973
reno'd 1978 april
printout of input data
```


```fortran
array transf(2,4,500) contains the 1000 real*4
elements of the altitude grid for each of
4 possible planets which are equivilenced to
the real*8 harmonic coefficients in /scoef4/
```


## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `bdctrl.inc`
- `dtparm.inc`
- `empcnd.inc`
- `ethhar.inc`
- `fcntrl.inc`
- `france.inc`
- `funcon.inc`
- `inodta.inc`
- `lcntrl.inc`
- `monhar.inc`
- `namtim.inc`
- `nrmwgt.inc`
- `obsdta.inc`
- `param.inc`
- `plndta.inc`
- `plnhar.inc`
- `scoef4.inc`
- `smlbdy.inc`
- `timstf.inc`

## Arguments

- `noprnt`
- `iseq`
- `nstop`

## Calls

- check
- convrt
- [ebcdi](ebcdi)
- ebcdix
- inwrit
- movebl
- mvc
- newpg
- pagchk
- page
- paghed
- pagset
- perchk
- plink
- plog9
- [prnacm](prnacm)
- prncrd
- prnfil
- prnobs
- prnpsr
- prnstr
- suicid
- timrit

## Called By

- ...

## Notes

- ...
