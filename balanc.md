# `balanc`

**Defined in:** `rg.f`

**Created:** 1969

## Description

***BEGIN PROLOGUE  BALANC
***DATE WRITTEN   760101   (YYMMDD)
***REVISION DATE  830518   (YYMMDD)
***CATEGORY NO.  D4C1A
***KEYWORDS  EIGENVALUES,EIGENVECTORS,EISPACK
***AUTHOR  SMITH, B. T., ET AL.
***PURPOSE  Balances a general REAL matrix and isolates eigenvalue
whenever possible.
***DESCRIPTION

This subroutine is a translation of the ALGOL procedure BALANCE,
NUM. MATH. 13, 293-304(1969) by Parlett and Reinsch.
HANDBOOk FOR AUTO. COMP., Vol.II-LINEAR ALGEBRA, 315-326(1971).

This subroutine balances a REAL matrix and isolates
eigenvalues whenever possible.

On INPUT

NM must be set to the row dimension of two-dimensional
array parameters as declared in the calling program
dimension statement.

N is the order of the matrix.

A contains the input matrix to be balanced.

On OUTPUT

A contains the balanced matrix.

LOW and IGH are two integers such that A(I,J)
is equal to zero if
(1) I is greater than J and
(2) J=1,...,LOW-1 or I=IGH+1,...,N.

SCALE contains information determining the
permutations and scaling factors used.

Suppose that the principal submatrix in rows LOW through IGH
has been balanced, that P(J) denotes the index interchanged
with J during the permutation step, and that the elements
of the diagonal matrix used are denoted by D(I,J).  Then
SCALE(J) = P(J),    for J = 1,...,LOW-1
= D(J,J),      J = LOW,...,IGH
= P(J)         J = IGH+1,...,N.
The order in which the interchanges are made is N to IGH+1,
then 1 TO LOW-1.

Note that 1 is returned for IGH if IGH is zero formally.

The ALGOL procedure EXC contained in BALANCE appears in
BALANC  in line.  (Note that the ALGOL roles of identifiers
K,L have been reversed.)

Questions and comments should be directed to B. S. Garbow,
Applied Mathematics Division, ARGONNE NATIONAL LABORATORY
------------------------------------------------------------------
***REFERENCES  B. T. SMITH, J. M. BOYLE, J. J. DONGARRA, B. S. GARBOW,
Y. IKEBE, V. C. KLEMA, C. B. MOLER, *MATRIX EIGEN-
SYSTEM ROUTINES - EISPACK GUIDE*, SPRINGER-VERLAG,
1976.
***ROUTINES CALLED  (NONE)
***END PROLOGUE  BALANC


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
