# `gfield`

**Type:** subroutine

**Defined in:** `gfield.f`

**Definition:** `subroutine GFIELD(x0,rot,j,c,s,gm,a,nz,nt,irq,gru,`

## Description

```fortran
gfield evaluates the gradient of a spherical harmonic potential
field, as well as the partial derivatives of the resulting
force field wrt the harmonic coefficients and the three
coordinate directions.
```


```fortran
i n p u t   p a r a m e t e r s
x0  position vector of the point of evaluation
rot rotation matrix to go from fundamental coord.system to
to body-fixed coords.(ignored unless irq's ten-digit set)
j   zonal coefficient array, starts with j2
c   tesseral cosine coefficient array, starts with c21
s   tesseral   sine coefficient array, starts with s21
gm  big g times mass of the gravitating body
a   radius of body corresponding to coefficient values
nz  maximum index of zonal coefficient array being used
nt  highest degree for tesseral coefficients
irq request code:
irq defines the requested options. it is a packed base-ten
number, with digits of 1 or 0 indicating whether or not a
particular option is desired. example:irq=101 means include
1/r**2 term & supply harmonic partials.
```


```fortran
(power of ten)      (value of 1 implies)
1        include central body force(1/r**2).
10        x0 is supplied in a reference coord.
system: use rot to rotate into body-fixed
coordinates, and rotate results back
into the reference system.
100        return harmonic coefficient partials.
1000        return the tensor representing the partial
of the potential gradient wrt the three
coordinate directions.
```


```fortran
r e t u r n   p a r a m e t e r s
gru           minus the gradient of the potential, u
dgrudx(i,k)   partial of gru(i) wrt x(k)
dgrudj(i,n)   partial of gru(i) wrt j(n)
dgrudc(i,nm)  partial of gru(i) wrt c(nm)
dgruds(i,nm)  partial of gru(i) wrt s(nm)
```


## Included Files

_None._

## Arguments

- _Not available._

## Calls

- legnd2
- [legndr](legndr)
- [prodct](prodct)

## Called By

- ...

## Notes

- ...
