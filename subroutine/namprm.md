# `namprm`

**Type:** subroutine

**Defined in:** `namprm.f`

**Definition:** `subroutine NAMPRM(numpar, names, iskale, xnom)`

## Description

### d. white  april 1973  subroutine namprm

generates an array of names for all parameters adjusted in
this run.  most names have two 8 character parts.  formats are
1.  observing site coordinates
sitename rad, long, lat, up, west, or north
2.  equator - equinox corrections
sitesrie denox, dequat, or dlat
   *  2a. sky corrections (star catalog error models)
ctlgname nn
3.  solar system parameters
mass     bodyname
prmterxx
relfct, gmvary, sunhar, etc.
4.  et-ut2 dates
et-ut2   jd
5.  spot coordinates
spot     rad, long, or lat
6.  radar biases
rsitssit srienp(td or ds)
e.g., 14ds14ds mm7104ds
7.  phase corrections
sitesrie  plxxphcx
e.g., 6usn6956 pl01phc3
8.  body ic's
bodyname a (or e, inc, asc, etc)
bodyname x (or y, x', etc)
bodyname r (or ra, flaz, etc)
bodyname cond(x)
9.  body parameters
bodyname con(x)
10. body harmonics
bodyname j(x), c(x,x), or s(x,x)
11. body rotation/shape parameters
first character of bodyname is minus sign, except for
planets, which are called 'shpmrcry', etc.
12. pulsar parameters
plsrxxxx con(x)



## Included Files

- `globdefs.inc`
- `aprtbf.inc`
- `dtparm.inc`
- `empcnd.inc`
- `eqenox.inc`
- `ethhar.inc`
- `inodta.inc`
- `lcntrl.inc`
- `monhar.inc`
- `namtim.inc`
- `param.inc`
- `plnhar.inc`
- `prmnms.inc`
- `psrstf.inc`
- `scoef4.inc`
- `skystf.inc`
- `stcord.inc`

## Arguments

- `numpar`
- `names`
- `iskale`
- `xnom`

## Calls

- [bdyprm](bdyprm)
- [ebcdi](ebcdi)
- [hrmprm](hrmprm)
- [mvc](mvc)
- [phsprm](phsprm)
- [rbsprm](rbsprm)
- [shpprm](shpprm)
- [sptprm](sptprm)
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
