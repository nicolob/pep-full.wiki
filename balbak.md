# `balbak`

**Defined in:** `rg.f`

**Created:** 1969

## Description

***BEGIN PROLOGUE  BALBAK
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4C4
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Forms eigenvectors of REAL general matrix from
eigenvectors of matrix output from BALANC.
***DESCRIPTION

This subroutine is a translation of the ALGOL procedure BALBAK,
NUM. MATH. 13, 293-304(1969) by Parlett and Reinsch.
HANDBOOK FOR AUTO. COMP., Vol.II-LINEAR ALGEBRA, 315-326(1971).

This subroutine forms the eigenvectors of a REAL GENERAL
matrix by back transforming those of the corresponding
balanced matrix determined by  BALANC.

On INPUT

NM must be set to the row dimension of two-dimensional
array parameters as declared in the calling program
dimension statement.

N is the order of the matrix.

LOW and IGH are integers determined by  BALANC.

SCALE contains information determining the permutations
and scaling factors used by  BALANC.

M is the number of columns of Z to be back transformed.

Z contains the real and imaginary parts of the eigen-
vectors to be back transformed in its first M columns.

On OUTPUT

Z contains the real and imaginary parts of the
transformed eigenvectors in its first M columns.

Questions and comments should be directed to B. S. Garbow,
Applied Mathematics Division, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  (NONE)
***END PROLOGUE  BALBAK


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
