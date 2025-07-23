# `eatzmp`

**Type:** subroutine

**Defined in:** `eatzmp.f`

**Definition:** `subroutine EATZMP(i,temp,press,rh,wetzi,dryzi)`

## Description

```fortran
computes the total zenith path delay due to the Earth's atmosphere
using the Mendes and Pavlis model of 2004
Geophysical Research Letters, Vol 31, L14602, 2004
which I also call Paper A
```


```fortran
Paper A cites work by Ciddor, 1996
Ciddor, P. E (1996) Refractive index of air:
New equations for the visible and near infrared,
Applied Optics, 35, 1566-1573
which I also call Paper B
```


```fortran
Paper B (Ciddor) cites the work of James C. Owens
J. C. Owens, "Optical refractive index of air:
dependence on pressure, temperature and composition,"
Applied Optics, 6, 51-59, 1967
```


```fortran
temp, press, rh are local temperature (K), pressure (mb), and relative
humidity (fractional)
dryzi is the hydrostatic     zenith delay (eqn 26), in sec
wetzi is the non-hydrostatic zenith delay (eqn 38), in sec
i is the site number that gets passed from eatzdl.f
```


```fortran
k0 is k0  in Paper A and has units of microns**-2
k1 is k1* in Paper A and has units of microns**-2
k2 is k2  in Paper A and has units of microns**-2
k3 is k3* in Paper A and has units of microns**-2
```


```fortran
These parameters are taken from Paper A, page 2
w0 is a unitless parameter
w1 has units of um**-2
w2 has units of um**-4
w3 has units of um**-6
```


```fortran
A formula to convert relative humidity and temperature into
the water vapor pressure at the site (surface water vapor pressure)
Using the formalism of Marini and Murray, 1973
NASA Document X-591-73-351
```


```fortran
Cnrm and Snrm are the cos and sin of the geodetic (as opposed to the
.             geocentric) latitude.
c2lat = cos(2*phi) where phi is the geodetic latitude of the
.       observing site
hgt   = height of the tracking station above sea level (in km)
```


```fortran
Freq   = frequency of observation in Hz
Ltvel  = velocity of light in km/sec
sigsq  = square of the wavenumber
the wavenumber is the inverse of vacuum wavelength in microns
```


## Included Files

- `globdefs.inc`
- `param.inc`
- `sitcrd.inc`

## Arguments

- `i`
- `temp`
- `press`
- `rh`
- `wetzi`
- `dryzi`

## Calls

- paper

## Called By

- ...

## Notes

- ...
