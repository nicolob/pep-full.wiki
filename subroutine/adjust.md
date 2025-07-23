# `adjust`

**Type:** subroutine

**Defined in:** `adjust.f`

**Definition:** `subroutine ADJUST(keep)`

**Author:** ash/forni

**Created:** June 1969

## Description

```fortran
ash/forni    june 1969     subroutine adjust
rdr/kcl jan. 1980 add effect of the a priori to the norm
printout error analysis for all observations used in forming
normal equations.  make adjustments to site coordinates, equator-
equinox corrections, solar system parameters in this routine
and then to other parameters by calling appropriate routines in
the appropriate order. printout adjustments to inverse masses.
decide if convergence has been obtained in least squares iteration
```


```fortran
set scale factors for converting from unnormalized
gravitational potential harmonic adjustments to normalized
grav.pot.harmonic output (tesserals)
note: Fcthr1 must precede Fcthrt and be the same size, so that shape
models can use it for unit scaling.
```


```fortran
at this point file jout used to be rewound (if no prdict),
now jout is left open to the end of the job, allowing all
iterations to be written on jout and allowing jout to share
the same fortran unit number with mout .
```


## Included Files

- `globdefs.inc`
- `adjstf.inc`
- `aprtbf.inc`
- `cureph.inc`
- `dtparm.inc`
- `empcnd.inc`
- `eqenox.inc`
- `ethhar.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `lcntrl.inc`
- `monhar.inc`
- `namtim.inc`
- `param.inc`
- `plnhar.inc`
- `psrstf.inc`
- `rtsidesl.inc`
- `scail.inc`
- `scoef4.inc`
- `stcord.inc`

## Arguments

- `keep`

## Calls

- [adjast](adjast)
- [adjbdy](adjbdy)
- [adjfor](adjfor)
- [adjgrd](adjgrd)
- [adjhar](adjhar)
- [adjphs](adjphs)
- [adjrbs](adjrbs)
- [adjsky](adjsky)
- [adjspt](adjspt)
- [bskip](bskip)
- ebcdix
- [frmhed](frmhed)
- frstat
- [linchk](linchk)
- [newpg](newpg)
- pagchk
- paghed
- pagset
- [qread](qread)
- spot
- [suicid](suicid)
- [timrit](timrit)

## Called By

- ...

## Notes

- ...
