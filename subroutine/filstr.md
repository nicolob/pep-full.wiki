# `filstr`

**Type:** subroutine

**Defined in:** `filstr.f`

**Definition:** `subroutine FILSTR(b,side,buff,np,ipoch,jd1,jd2,kode)`

## Description

```fortran
restore filtered normal eqn for one epoch
kode=1 => restore forward only (last epoch)
kode=2 => restore backward only (first epoch)
kode=3 => add forward + backward (intermediate epoch)
kode<0 => read only (for skipping)
-1 forward, -2 backward, -3 both
```


## Included Files

- `cureph.inc`
- `filtds.inc`
- `filtim.inc`
- `inodta.inc`

## Arguments

- `b`
- `side`
- `buff`
- `np`
- `ipoch`
- `jd1`
- `jd2`
- `kode`

## Calls

- newpg
- pagchk
- pagset
- suicid

## Called By

- ...

## Notes

- ...
