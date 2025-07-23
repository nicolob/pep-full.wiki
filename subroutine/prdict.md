# `prdict`

**Type:** subroutine

**Defined in:** `prdict.f`

**Definition:** `subroutine PRDICT(jda,jdb,mode)`

**Author:** m.ash/l.friedman

**Created:** July 1969

## Description

```fortran
m.ash/l.friedman  july 1969   subroutine prdict
main program for prediction of new observed minus theory
residuals with error statistics and/or for performing harmonic
analysis of residuals
```


```fortran
decide if a predict is desired for this observation and get
applicable solutions into core.
mode=1  implies solution is in core already
mode=2  implies that we must check
```


## Included Files

- `globdefs.inc`
- `bernum.inc`
- `fcntrl.inc`
- `inodta.inc`
- `ktrap.inc`
- `obsdta.inc`
- `rtsidesl.inc`
- `prdmov.inc`
- `wrkcompr.inc`

## Arguments

- `jda`
- `jdb`
- `mode`

## Calls

- decorr
- getsol
- newpg
- oprmsg
- pagset
- plink
- prdeqs
- prdobs
- prdsid
- timrit
- zfill

## Called By

- ...

## Notes

- ...
