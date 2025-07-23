# `kp2ki`

**Type:** subroutine

**Defined in:** `kp2ki.f`

**Definition:** `subroutine KP2KI(kp, numki, ki)`

## Description

```fortran
subroutine kp2ki - j.f.chandler - 1982 january
convert old-style body integration controls to new (if
necessary).   kp(1-30) -> ki(1-n), kp(93-96) -> kp(1-4)
halt processing if already new form but too many ki's
```


## Included Files

- `maxkidat.inc`

## Arguments

- `kp`
- `numki`
- `ki`

## Calls

- suicid

## Called By

- ...

## Notes

- ...
