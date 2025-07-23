# `timdat`

**Defined in:** `timdat.f`

## Description


input: date - if the first 4 bytes are binary zero, then fill the
string with the current date as "mm/dd/yy"
output: revision of values in /TIMSTF/ common as follows

Dat1  = packed date for this reading and setting.
Ireal1= real time (binary integer centiseconds) for this call.
Constrained to increase by at least 1 on each call.
Itask = increment of task interval timer counted from when TIMDAT was
previously called (units of centiseconds).
Idayr = day of year in a format (only calculated if date(1)
has value 0 when sent to subroutine timdat).

haracter*8 date, tdate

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
