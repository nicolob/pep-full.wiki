# `obsred`

**Defined in:** `obsred.f`

**Created:** 1967

## Description


t.forni  december 1967  subroutine obsred
radar, optic, trnsit are the calling routines
read one record from iiobcn and / or iiabs1 if applicable
set up obscrd labeled common
set up switches for rest of run

mocpar = 0 compar called in midst of least squares iteration
read all three data sets iobcon, iobs, iabs1 which become in
subroutines of compar iiobcn, iiobs, iiabs1
mocpar = 1 compar called at end of least squares iteration to
calculate dummy observations
read only iobcon which become in subroutines of compar iiobcn

array dimensions

## Included Files

- `globdefs.inc`

## Arguments

- ...

## Calls

- ...

## Called By

- ...

## Notes

- ...
