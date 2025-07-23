# `wobble`

**Type:** subroutine

**Defined in:** `wobble.f`

**Definition:** `subroutine WOBBLE(jd, fract, x, y)`

**Author:** wobble

**Created:** from 1956

## Description

```fortran
determine wobble from 1956 to the present.  the source is
controlled by jct(33):
jct(33)=-1  use bih values tabulated in this routine at
10-day intervals to match usno a1-ut1
= 0  (default) after 3 jan 1969 use bih values in
subroutine bihut1 tabulated at 5-day intervals
to match bih a1-ut1; before 3 jan 1969, same as
for jct(33)= -1
= 1  use revised values determined from pep solutions
tabulated at 5-day interval in subroutine pepwob
```


## Included Files

- `fcntrl.inc`

## Arguments

- `jd`
- `fract`
- `x`
- `y`

## Calls

- [bihwob](bihwob)
- [wobblf](wobblf)
- wobils
- wobred
- xwobbl

## Called By

- ...

## Notes

- ...
