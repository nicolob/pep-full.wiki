# `sbset`

**Type:** subroutine

**Defined in:** `sbset.f`

**Definition:** `subroutine SBSET`

## Description

```fortran
setup initial condition for equations of motion and
equations for partial derivatives w.r.t. initial osculating
eliptic orbital elements
or initial position and velocity (depending on icnd)
*       start=1300
```


```fortran
metric parameters beta or gamma not equal to one give
principle of equivalence violation (unless ratio of
gravitational to total energy is zero), as do non-zero
deltas or deltap
```


```fortran
initialize central body tape reading
kkp(84)=0  ignore central body tape during integration
kkp(84)=1  read central body tape for positions, velocities only
kkp(84)=2  read central body tape for partials as well
```


## Included Files

- `globdefs.inc`
- `adams.inc`
- `astroi.inc`
- `bddtaint.inc`
- `b2dtaint.inc`
- `cnthar.inc`
- `drgprt.inc`
- `ellips.inc`
- `emmips.inc`
- `empcnd.inc`
- `ethhar.inc`
- `fcntrl.inc`
- `fmmips.inc`
- `funcon.inc`
- `gleaks.inc`
- `incon.inc`
- `inodta.inc`
- `intstf.inc`
- `lothrf.inc`
- `monhar.inc`
- `namtimq.inc`
- `nmstrt.inc`
- `param.inc`
- `petina.inc`
- `petuna.inc`
- `plnhar.inc`
- `prtpin.inc`
- `rstart.inc`
- `rtpars.inc`
- `sbstuf.inc`
- `scoef4.inc`
- `smlbdy.inc`
- `smlstf.inc`
- `sscon.inc`
- `stint.inc`
- `thratt.inc`
- `trghar.inc`
- `xprcom.inc`

## Arguments

- _Not available._

## Calls

- [asbset](asbset)
- elipt
- imitl
- [initl](initl)
- [jnitl](jnitl)
- legndr
- legset
- lunset
- mscset
- pagchk
- [plnhed](plnhed)
- plprd1
- [radvaf](radvaf)
- [restrt](restrt)
- sbzeng
- sj2set
- suicid
- [zfill](zfill)

## Called By

- ...

## Notes

- ...
