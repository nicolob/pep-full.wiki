# `angot`

**Type:** subroutine

**Defined in:** `angot.f`

**Definition:** `subroutine ANGOT(marta)`

**Author:** T.Forni

**Created:** November 1975

## Description

```fortran
T.Forni  November 1975 subroutine ANGOT
Special BCD site tape modified format of Mason's site tape
called by subroutine COMRIT if(JCT(45).ne.0)
Arecibo BCD site tape written on data set JCT(45).gt.0
Arecibo print out written on data set Jout in &NMLST1
```


```fortran
JCT(45)= 0   Only td&dop regular print in radar
JCT(45)< 0   Also print out on data set JOUT (&NMLST1)
of ra&decl, az&el, td&dop for receive time of
td&dop.
JCT(45)> 0   Also Arecibo BCD site tape on data set JCT(45).
```


```fortran
JCT(70)    packed bits controls for ANGOT
1 abbreviated print to JOUT in ANGOT if JCT(45).ne.0 (else verbose)
2 use mean equator/equinox of reference epoch (else true of date)
4 increase reference epoch by 50 yrs (else use default)
```


```fortran
end of observation series
limitation  only one target/site/frequency combination per run for
bcd site tape = jct(45).gt.0
send time work tape = senwkt=jct(45)+10
and only if(jct(45).ge.50)   is senwkt written
otherwise senwkt=0
```


## Included Files

- `globdefs.inc`
- `coord.inc`
- `fcntrl.inc`
- `funcon.inc`
- `inodta.inc`
- `loadid.inc`
- `mnsprt.inc`
- `namtim.inc`
- `number.inc`
- `nutprc.inc`
- `obscrd.inc`
- `param.inc`
- `redobs.inc`
- `sitcrd.inc`
- `yvect.inc`

## Arguments

- `marta`

## Calls

- [corchn](corchn)
- [cross](cross)
- [d2dms](d2dms)
- [ebcdi](ebcdi)
- [preces](preces)
- prodct
- s2dms
- [suicid](suicid)

## Called By

- ...

## Notes

- ...
