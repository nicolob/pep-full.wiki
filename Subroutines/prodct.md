# `prodct`

**Defined in:** `prodct.f`

**Created:** 1977 Dec

## Description

-----------------------------------------------------------------------
matrix multiplication

j.f.chandler  -  1977 dec 13
modified slightly 11/25/91 mam (sao)

a and b are the input matrices and c is the result: c = a * b

a is  k x m,  b is  m x n,  c is  k x n

If any of the dimensions are negative, then the corresponding array
is actually its own transpose: a(m,k) or b(n,m) or c(n,k).  The
absolute values of k, m, and n are used as the actual dimensions for
the arrays.

For example, suppose we have A(3,2), B(2,8), and C(3,8). A call
would look like

call PRODCT( A, B, C, 3, 2, 8 )

On the other hand, suppose A and C are dimensioned A(2,3) and C(8,3).
Then

call PRODCT( A, B, C, -3, 2, -8 )

would put transpose(A) * B into transpose(C).

If any dimensions are zero, the results may be incorrect, but there
are no other adverse effects.

-----------------------------------------------------------------------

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
