# `hqr`

**Defined in:** `rg.f`

**Created:** 1970

## Description

***BEGIN PROLOGUE  HQR
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4C2B
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Computes eigenvalues of a REAL upper Hessenberg matrix
using the QR method.
***DESCRIPTION

This subroutine is a translation of the ALGOL procedure HQR,
NUM. MATH. 14, 219-231(1970) by Martin, Peters, and Wilkinson.
HANDBOOK FOR AUTO. COMP., VOL.II-LINEAR ALGEBRA, 359-371(1971).

This subroutine finds the eigenvalues of a REAL
UPPER Hessenberg matrix by the QR method.

On INPUT

NM must be set to the row dimension of two-dimensional
array parameters as declared in the calling program
dimension statement.

N is the order of the matrix.

LOW and IGH are integers determined by the balancing
subroutine  BALANC.  If  BALANC  has not been used,
set LOW=1, IGH=N.

H contains the upper Hessenberg matrix.  Information about
the transformations used in the reduction to Hessenberg
form by  ELMHES  or  ORTHES, if performed, is stored
in the remaining triangle under the Hessenberg matrix.

On OUTPUT

H has been destroyed.  Therefore, it must be saved
before calling  HQR  if subsequent calculation and
back transformation of eigenvectors is to be performed.

WR and WI contain the real and imaginary parts,
respectively, of the eigenvalues.  The eigenvalues
are unordered except that complex conjugate pairs
of values appear consecutively with the eigenvalue
having the positive imaginary part first.  If an
error exit is made, the eigenvalues should be correct
for indices IERR+1,...,N.

IERR is set to
Zero       for normal return,
J          if the J-th eigenvalue has not been
determined after a total of 30*N iterations.

Questions and comments should be directed to B. S. Garbow,
APPLIED MATHEMATICS DIVISION, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  (NONE)
***END PROLOGUE  HQR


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
