# `eltran`

**Defined in:** `rg.f`

**Created:** 1970

## Description

***BEGIN PROLOGUE  ELTRAN
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4C4
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Accumulates the stabilized elementary similarity
transformations used in the reduction of a REAL general
matrix to upper Hessenberg form by ELMHES.
***DESCRIPTION

This subroutine is a translation of the ALGOL procedure ELMTRANS,
NUM. MATH. 16, 181-204(1970) by Peters and Wilkinson.
HANDBOOK FOR AUTO. COMP., VOL.II-LINEAR ALGEBRA, 372-395(1971).

This subroutine accumulates the stabilized elementary
similarity transformations used in the reduction of a
REAL GENERAL matrix to upper Hessenberg form by  ELMHES.

On INPUT

NM must be set to the row dimension of two-dimensional
array parameters as declared in the calling program
dimension statement.

N is the order of the matrix.

LOW and IGH are integers determined by the balancing
subroutine  BALANC.  If  BALANC  has not been used,
set LOW=1, IGH=N.

A contains the multipliers which were used in the
reduction by  ELMHES  in its lower triangle
below the subdiagonal.

INT contains information on the rows and columns
interchanged in the reduction by  ELMHES.
only elements LOW through IGH are used.

On OUTPUT

Z contains the transformation matrix produced in the
reduction by  ELMHES.

Questions and comments should be directed to B. S. Garbow,
APPLIED MATHEMATICS DIVISION, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  (NONE)
***END PROLOGUE  ELTRAN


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
