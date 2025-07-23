# `astrd1`

**Type:** subroutine

**Defined in:** `astrd1.f`

**Definition:** `subroutine ASTRD1(lice, nplnt, kp)`

## Description

```fortran
J.F.Chandler - 1976 July
Read 1st 5 records of asteroid/satellite tape,
2 header, 3 data records.
If LICE = 0 print out header stuff.
NPLNT is integrated body, ignore it, even if on the tape.
KP is array of control integers for  ast/sat group.
```


## Included Files

- `b2dtaint.inc`
- `fcntrl.inc`
- `inodta.inc`

## Arguments

- `lice`
- `nplnt`
- `kp`

## Calls

- newpg
- rdatap
- suicid

## Called By

- ...

## Notes

- ...
