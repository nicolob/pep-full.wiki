# `shadow`

**Type:** subroutine

**Defined in:** `shadow.f`

**Definition:** `subroutine SHADOW`

## Description

```fortran
shadow computation - geometric model
lambda = 1 - no shadow
lambda = 0 - no sunlight
0.lt.lambda.lt.1 - partial shadow
```


```fortran
tlag is the light propagation time (days) from the central
body to the s/c.
sbcorx is the position of the s/c wrt the central body---
s/c at current time / central body earlier by tlag
```


## Included Files

- `globdefs.inc`
- `funcon.inc`
- `lothrf.inc`
- `param.inc`
- `prtcod.inc`
- `sbthng.inc`

## Arguments

- _Not available._

## Calls

- [cross](cross)
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
