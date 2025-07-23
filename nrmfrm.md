# `nrmfrm`

**Defined in:** `nrmfrm.f`

**Created:** 1970

## Description

m.ash  feb 1970   r.reasenberg may 1973   subroutine nrmfrm
main program for restoring normal equations from saved normal eqs.
changed to use qread and iptr oct 1970  r.reasenberg
modified for filter oct 1970  r.reasonberg
further changes jan 1974 by d.white

parameters
iptr = integer vector to hold order of rows of normal eqs
b    = lower diagonal half of symmetric coefficient matrix of
restored normal equations (passed through calling sequence
rather than through common /nrmmat/ for filter)
icv  = input/output control integers (see below for explanation)
icv(1)    >0        jtape<=1
imats = imat1 (or imat2, see icv(5))
=0        0<jtape<=nummt0
imats = imat0(jtape)
<0        apriori format(title+ptrs+equations)
imats = icv(4)
icv(2)=niobc
niobc =-1 do not read iobcon
niobc = 1 iobcon has been read
niobc = 0 ready to read iobcon
icv(3)   not used
icv(4)    imats + 100 * jmata
on return, set to last-used imats
icv(5) = 0 normal call
= 1 set imats to imat2 if sne already formed on imat2
.ge.2 call only to get iptr from eqns on imat2
(imats = imat2)
also return mesmt1,ermes1 from imat2
icv(6) = 0 old logic, no DPSNEC
> 0 binary coded DPSNEC control
1 bit: copy all nominals from imat0(1)
2 bit: print free-parameter differences
4 bit: print fixed-parameter differences
64 bit: suppress rhs correction
icv(7) = binary flags for data/a priori restoration
1: restoring a priori normal eqns
2: print out summaries
4: saved a prioris already encountered
jmata
0   restore n.e.
1   skip r.h.s. of n.e.  (increment left side)
(also skip error statistics)
2   skip l.h.s. of n.e.  (increment right side)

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
