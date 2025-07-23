# `planet`

**Type:** subroutine

**Defined in:** `planet.f`

**Definition:** `subroutine PLANET(kfit)`

**Author:** m.e.ash

**Created:** March 1968

## Description

```fortran
m.e.ash  march 1968  subroutine planet
main program for n-body, earth-moon barycenter, planet-asteroid,
and satellite-probe numerical integrations
kfit=0 integrations are in midst of orbit fitting iterations
kfit=1 integrations are after orbit fitting convergence, extend
integration interval without partials, change output tape
updated feb. 1980   kcl: tcon added
```


```fortran
kkp(96)=   number of days from epoch in first time direction
for reintegration of equations of motion after orbit
convergence
kkp(97)= 0 no partials integrated in reintegration of equations of
motion after orbit fit convergence
kkp(97)= 1 partials are integrated in reintegration of equations of
motion after orbit fit convergence
kkp(98)=   number of days from epoch in second time direction
for reintegration of equations of motion after orbit fit
convergence
kkp(99)=   output tape number for reintegration of equations of motion
after orbit fit convergence if jct(79)=1
```


## Included Files

- `globdefs.inc`
- `aacoff.inc`
- `aprtbf.inc`
- `bdctrl.inc`
- `empcnd.inc`
- `fcntrl.inc`
- `inodta.inc`
- `namtimq.inc`
- `param.inc`
- `petina.inc`
- `petuna.inc`
- `plndta.inc`
- `stbtst.inc`
- `stint.inc`
- `timstf.inc`

## Arguments

- `kfit`

## Calls

- [adam](adam)
- [astrd1](astrd1)
- bodset
- ebcdix
- [mnprd1](mnprd1)
- newpg
- [numint](numint)
- oprmsg
- pagset
- plink
- plprwd
- prtrd1
- [rroad](rroad)
- sbset
- suicid
- timrtc
- to

## Called By

- ...

## Notes

- ...
