# `form`

**Type:** subroutine

**Defined in:** `form.f`

**Definition:** `subroutine FORM(b)`

## Revision History

- paul macneil january, 1978 modified for iteration

## Description

```fortran
smear covariances
pages 3-6 of memo
p** -1 is replaced by m** -1 (ie i-(k-1)/(k-1) is replaced by
i(k)/(k-1) addsmr used methods outlined on pgs 3-6 to execute
eq 5 of memo
```


```fortran
save lhs in direct access for use
mfile now has i(k/k-1) for forward only rhs is also written but
overwritten in use write so that record calc done correctly
(i(k/k)-delta b)
```


## Included Files

- `fcntrl.inc`
- `filptr.inc`
- `filstf.inc`
- `filtda.inc`
- `filtds.inc`
- `filtim.inc`
- `inodta.inc`
- `rtside.inc`

## Arguments

- `b`

## Calls

- addsmr
- ebcdix
- [frmwtr](frmwtr)
- [newpg](newpg)
- [nrmset](nrmset)
- pagset
- [rinsne](rinsne)
- [rsmat](rsmat)
- [suicid](suicid)
- to
- [wfilde](wfilde)
- [wfiltr](wfiltr)
- xpmpo

## Called By

- ...

## Notes

- ...
