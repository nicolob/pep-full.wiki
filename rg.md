# `rg`

**Defined in:** `rg.f`

**Created:** 1976

## Description

***BEGIN PROLOGUE  RG
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4A2
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Computes eigenvalues and, optionally, eigenvectors of a
real general matrix.
***DESCRIPTION

This subroutine calls the recommended sequence of
subroutines from the eigensystem subroutine package (EISPACK)
To find the eigenvalues and eigenvectors (if desired)
of a REAL GENERAL matrix.

On Input

NM  must be set to the row dimension of the two-dimensional
array parameters as declared in the calling program
dimension statement.

N  is the order of the matrix  A.

A  contains the real general matrix.

MATZ  is an integer variable set equal to zero if
only eigenvalues are desired.  Otherwise it is set to
any non-zero integer for both eigenvalues and eigenvectors.

On Output

WR  and  WI  contain the real and imaginary parts,
respectively, of the eigenvalues.  Complex conjugate
pairs of eigenvalues appear consecutively with the
eigenvalue having the positive imaginary part first.

Z  contains the real and imaginary parts of the eigenvectors
if MATZ is not zero.  If the J-th eigenvalue is real, the
J-th column of  Z  contains its eigenvector.  If the J-TH
eigenvalue is complex with positive imaginary part, the
J-th and (J+1)-th columns of  Z  contain the real and
imaginary parts of its eigenvector.  The conjugate of this
vector is the eigenvector for the conjugate eigenvalue.

IERR  is an integer output variable set equal to an
error completion code described in section 2B of the
documentation.  The normal completion code is zero.

IV1  and  FV1  are temporary storage arrays.

Questions and comments should be directed to B. S. Garbow,
APPLIED MATHEMATICS DIVISION, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  BALANC,BALBAK,ELMHES,ELTRAN,HQR,HQR2
***END PROLOGUE  RG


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
