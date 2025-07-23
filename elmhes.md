# `elmhes`

**Defined in:** `rg.f`

**Created:** 1968

## Description

***BEGIN PROLOGUE  ELMHES
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4C1B2
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Reduces REAL general matrix to upper Hessenberg form
stabilized elementary similarity transformations.
***DESCRIPTION

This subroutine is a translation of the ALGOL procedure ELMHES,
NUM. MATH. 12, 349-368(1968) by Martin and Wilkinson.
HANDBOOK FOR AUTO. COMP., VOL.II-LINEAR ALGEBRA, 339-358(1971).

Given a REAL GENERAL matrix, this subroutine
reduces a submatrix situated in rows and columns
LOW through IGH to upper Hessenberg form by
stabilized elementary similarity transformations.

On INPUT

NM must be set to the row dimension of two-dimensional
array parameters as declared in the calling program
dimension statement.

N is the order of the matrix.

LOW and IGH are integers determined by the balancing
subroutine  BALANC.  If  BALANC  has not been used,
set LOW=1, IGH=N.

A contains the input matrix.

On OUTPUT

A contains the Hessenberg matrix.  The multipliers
which were used in the reduction are stored in the
remaining triangle under the Hessenberg matrix.

INT contains information on the rows and columns
interchanged in the reduction.
Only elements LOW through IGH are used.

Questions and comments should be directed to B. S. Garbow,
APPLIED MATHEMATICS DIVISION, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  (NONE)
***END PROLOGUE  ELMHES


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
