# `syminq`

**Type:** subroutine

**Defined in:** `syminq.f`

**Definition:** `subroutine SYMINQ(a,b,n,m,pvrow,pvcol,iuse,pvrwb,ierinv)`

## Description

```fortran
dimension a(n*(n+1)/2),b(n,m),pvrow(n),pvcol(n),iuse(n),pvrwb(m)
subroutine syminq - j.f.chandler - 1989 feb
based on syminv, but modified to avoid extended-precision
divisions as much as possible (only one needed per row)
```


## Included Files

_None._

## Arguments

- `a`
- `b`
- `n`
- `m`
- `pvrow`
- `pvcol`
- `iuse`
- `pvrwb`
- `ierinv`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
