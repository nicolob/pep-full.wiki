# `bodset`

**Type:** subroutine

**Defined in:** `bodset.f`

**Definition:** `subroutine BODSET(lice)`

## Description

```fortran
definitions:
nbody = number of bodies being integrated. may include the moon.
nbodyp= number of planets being integrated, excluding the moon.
nbodyx= number of bodies included in GR calculations, aside from the
sun. may include the moon.
jembry= pointer to embary in the list of integrated bodies, if present
jmoon = pointer to moon in the list of integrated bodies, if present
jmoonx= pointer to moon in extended list for handling relativity
```


```fortran
setup for violation of principle of equivalence
Metric parameters beta or gamma not equal to one give principle of
equivalence violation (unless ratio of gravitational to total energy
is zero), as does non-zero Deltas.  In this case, the array xsp3 is
no longer simply the vector divided by distance cubed, but includes
the violation factor.  Similarly, mfac is no longer 1 + the planet
mass, but also includes the violation.
```


## Included Files

- `globdefs.inc`
- `adams.inc`
- `bdctrl.inc`
- `bddtaint.inc`
- `bodstf.inc`
- `ellips.inc`
- `empcnd.inc`
- `funcon.inc`
- `incon.inc`
- `inodta.inc`
- `intstf.inc`
- `metuna.inc`
- `namtim.inc`
- `nmstrt.inc`
- `param.inc`
- `petina.inc`
- `plndta.inc`
- `rstart.inc`
- `stint.inc`

## Arguments

- `lice`

## Calls

- bdrest
- bodast
- bodhed
- elipt
- [initl](initl)
- [morset](morset)
- sj2set
- suicid

## Called By

- ...

## Notes

- ...
