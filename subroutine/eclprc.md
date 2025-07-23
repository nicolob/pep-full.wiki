# `eclprc`

**Type:** subroutine

**Defined in:** `eclprc.f`

**Definition:** `subroutine ECLPRC(jd, fract, mnrt1)`

**Author:** ash/freed

**Created:** October 1968

## Revision History

- Modified Aug 1972 by R.King to calculate orbit quantities for

## Description

```fortran
ash/freed   oct 1968   subroutine eclprc
Determine mean lunar orbit orientation angles and AA trans-
formation matrix from ecliptic of date to equator of reference
epoch because mean lunar orbit package was not called.
Modified Aug 1972 by R.King to calculate orbit quantities for
lunar rotation integration.
```


```fortran
MNRT1= 0 LUNORB or ROTMAT is calling routine, determine
anomx, asc, per, and aa matrix
1 MORFN is calling routine, determine long, asc,
their time derivatives, and aa matrix
```


## Included Files

- `aacoff.inc`
- `funcon.inc`
- `orbstf.inc`
- `precmn.inc`

## Arguments

- `jd`
- `fract`
- `mnrt1`

## Calls

- _None detected._

## Called By

- ...

## Notes

- ...
