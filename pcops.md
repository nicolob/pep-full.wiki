# `pcops`

**Defined in:** `pcops.f`

**Created:** 1977 Sep

## Description

j.f.chandler  -  1977 sep
subroutine to oversee copying of partials from old obslib
tape.  the decision whether to copy or compute is based on
the value of ict(4).
ict(4)=-3  do quick copy of all partials.
-2  do quick copy, provided that all partials exist on old
tape.  if some do not, act as if ict(4)=0.
* * * note * * in quick copy this routine is never called.
-1  copy only if new l vector is not set. (not implemented)
0  copy if old partial exists (except partials w.r.t. probe
parameters and certain other cases subject to change).
1  always compute partials.  iabs1 is set to zero in obsred
to indicate this option (or if there is no old tape)

arguments to pcops
haracter*4 ivec

## Included Files

_None._

## Arguments

- ...

## Calls

- ...

## Called By

- ...

## Notes

- ...
