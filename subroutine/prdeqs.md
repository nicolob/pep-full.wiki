# `prdeqs`

**Type:** subroutine

**Defined in:** `prdeqs.f`

**Definition:** `subroutine PRDEQS(nfirst)`

## Description

```fortran
nsite1 = 1,...  receiving observing site is site(1-2,nsite1)
(if 0, observing site noninput)
nsite2 = 1,...  sending observing site is site(1-2,nsite2)
(if 0, no sending site, or noninput and diff.)
(if -1, sending site noninput and same)
nplnt0 = planet number of observed body
0= sun
1= mercury
2= venus
4= mars
5= jupiter
6= saturn
7= uranus
8= neptune
9= pluto
10=moon
11,...,30  other natural planets, asteroids or satellites
31,....    artificial space probes integrated in planet link
klan   = 1...u_mxpl observed or central body is nplnt(klan)
klan   = u_mxpl+1   observed or central body is moon
klan   = u_mxpl+2   observed or central body is sun
klan   = 0          none of these
klanb  = 1...u_mxpl observed body is nplnt(klanb) read in
subroutine sbreed.  if npcent(klanb) not 0,
then nplnt(klan)= npcent(klanb), otherwise klan=0
if klanb is not 0.
nspot  = 1,...u_mxspt observed spot is spot(nspot)  (if 0, no spot)
nrbias = 1,...u_mxrbs radar biases are rbias(1-2,nrbias)
nphase = 1,...u_mxphs optical phase correction coefficients are
aphase(1-9,nphase)
neqnox = 1,...u_mxeqn optical equinox-equator, etc. corrections are
eqnx(1-3,neqnox)
```


```fortran
setup iptr vector from ipts vector
ipts(i)= derivative number on observation library tape for row i of
normal equations, i=1,nparam
iptr(i)= row number in normal equations of derivative i on observation
library tape, i=1,numpar
```


## Included Files

- `globdefs.inc`
- `anctrl.inc`
- `bernum.inc`
- `dtparm.inc`
- `eqenox.inc`
- `ethhar.inc`
- `fcntrl.inc`
- `inodta.inc`
- `ktrap.inc`
- `lcntrl.inc`
- `monhar.inc`
- `phase.inc`
- `plnhar.inc`
- `psrstf.inc`
- `rdbias.inc`
- `scoef4.inc`
- `skystf.inc`
- `sptcrd.inc`
- `stcord.inc`
- `wrkcompm.inc`

## Arguments

- `nfirst`

## Calls

- grdsid
- [prdbdy](prdbdy)
- prdgrd
- prdhar
- prdprm
- prdvct
- suicid
- zfill

## Called By

- ...

## Notes

- ...
