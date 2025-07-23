# `gausei`

**Type:** subroutine

**Defined in:** `gausei.f`

**Definition:** `subroutine GAUSEI(a, b, x, n, k2, epst, iersol)`

## Description

```fortran
subroutine gausei finds the improved solutions of a
system of linear equations, using gauss-seidel method
it is suposed a priori that we know the first estimation
of the solutions - the calling sequence is the following
```


```fortran
where:
a = lower diagonal half of the symmetric coefficient
matrix a
b = right hand side fo the equations
x = first estimations of the solutions and also,
final solution
n = rank of the matrix a
k2 = maximum number of iterations
epst= error estimation, program will be stopped
when  (x(new)-x(old)) < (epst*x(old))
iersol is a warning message so that
if the returned value of iersol is different
from zero, it means that something was wrong in the
clean-up of the solution
arguments
```


## Included Files

- `inodta.inc`

## Arguments

- `a`
- `b`
- `x`
- `n`
- `k2`
- `epst`
- `iersol`

## Calls

- gausei
- stornd
- xadd
- xadd8
- xdiv8
- xload8
- xmul8
- xstore
- xsub

## Called By

- ...

## Notes

- ...
