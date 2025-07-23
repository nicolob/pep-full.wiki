# `eval`

**Type:** subroutine

**Defined in:** `eval.f`

**Definition:** `subroutine EVAL(l2,ngo)`

## Description

```fortran
ngo=1 planet-asteroid integration (obsolete)
planet)
ngo=2 moon integration (obsolete)
ngo=3 satellite-probe integration (numint called by planet)
ngo=4 n-body integration (numint called by subroutine planet)
ngo=5 earth rotation integration
ngo=6 moon  rotation integration (obsolete)
ngo=7 planet rotation integration
ngo=8 moon orbit and rotation integration
```


```fortran
intm
0  correct 2 times -- old form of integration
-1  royal road mod. -- 1 correction
1  *.-1 plus pseudo correction with dadx matrix
(not tested)
```


## Included Files

- `globdefs.inc`
- `dumdum.inc`
- `incon.inc`
- `inodta.inc`
- `output.inc`
- `stbtst.inc`

## Arguments

- `l2`
- `ngo`

## Calls

- stornd
- suicid
- xadd8
- xload8

## Called By

- ...

## Notes

- ...
