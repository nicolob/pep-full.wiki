# `pepmain`

**Type:** main program

**Defined in:** `pepmain.f`

**Author:** Ash

**Created:** October 1969

## Description

### main      m.e.ash   oct 1969   main program (always in core storage)

Main program for PEP (Planetary Ephemeris Program)
Designed to run on an IBM 360 model 67 computer using overlay, it
now runs on an IBM 370 model 168 or any plug-compatible.


[MAIN](pepmain) first calls subroutine [TIMDAT](timdat) to set the interval timers and
determine the calendar date.  Then it calls subroutine [INPUT](input) to
set up and read the input control and data constants.


Then it enters the least squares analysis loop, incrementing the
variable [ITERAT](iterat) each time through the loop.  A passage through
the loop consists of
1.  numerical integrations of equations of motion and equations for partials of motion,
2.  computation of observed minus theoretical value of observations and partial derivatives of theoretical value of observations with respect to parameters to be adjusted, and
3.  formation and solution of normal equations and adjustment of parameters.

```
      The perturbing planet data sets can be updated at the completion
      of each passage through the loop, but this feature is unused for
      now because of the n-body integration feature.
 
      The time for each passage through the loop is printed out
      and tapes can be saved before starting the next loop if desired.
 
      Upon exiting from the least squares analysis loop, one can:
            (1) compute theoretical value of dummy observations with
                newly adjusted parameters (skipped if no adjustments),
            (2) predict new observed minus theory from old observed
                minus theory, partials of observations and adjustments,
            (3) punch adjusted parameters in format required by input
                link so program can be restarted where this iteration
                stopped, and
            (4) calculate and save uncorrelated portion of observable
                partial derivatives (mutually exclusive with predict
                feature).
```

      The [block](blokdata1) data subroutine for MAIN has comment cards listing
      (1) overlay structure of PEP;
      (2) alphabetic list of all subroutines with for each subroutine
          its entry points, the overlay link in which it appears, the
          subroutines which call it and the subroutines it calls;
      (3) alphabetic list of all labelled commons with for each labelled
          common its length (unreliable), the overlay link in which it
          appears and the subroutines which reference it.
 
      INPUT and its subroutines have comment cards explaining all the
      input control and data constants.
 


```
Upon exiting from the least squares analysis loop, one can:
(1) compute theoretical value of dummy observations with
newly adjusted parameters (skipped if no adjustments),
(2) predict new observed minus theory from old observed
minus theory, partials of observations and adjustments,
(3) punch adjusted parameters in format required by input
link so program can be restarted where this iteration
stopped, and
(4) calculate and save uncorrelated portion of observable
partial derivatives (mutually exclusive with predict
feature).
```


```fortran
The block data subroutine for MAIN has comment cards listing
(1) overlay structure of PEP;
(2) alphabetic list of all subroutines with for each subroutine
its entry points, the overlay link in which it appears, the
subroutines which call it and the subroutines it calls;
(3) alphabetic list of all labelled commons with for each labelled
common its length (unreliable), the overlay link in which it
appears and the subroutines which reference it.
```


```fortran
ICT(1) =-1 no comparison of theory and observation, no least squares
analysis
ICT(1) = 0 comparison of theory and observation, no parameters
adjusted
ICT(1) =positive, maximum number of least squares iterations involving
integration,comparison of theory and observation,solution
of normal equations,adjustment of parameters
```


```fortran
ICT(5) =-1 no initialization or forming of normal equations from
subset of saved normal equations
ICT(5) = 0 initialize normal equations from subset of saved normal
equations, process additional observations and solve
normal equations for ict(1).gt.0 and iterat=1,2,3,...
ICT(5) = 1 for iterat=1, form normal equations from subset of saved
normal equations and solve them if ict(1).gt.0 (for
iterat.gt.1, behaves like ict(5)=-1 if ict(1).gt.1)
ICT(5) = 2 for iterat=1, restore statistics, scale factors, solution
and inverse of normal equations from saved quantities on
data set jmat if ict(1).gt.0 (for
iterat.gt.1, behaves like ict(5)=-1 if ict(1).gt.1)
ICT(5) = 3 same as ict(5)=2, iterat=1 except go to compar link
first to generate an observation library tape
ICT(5) = 4 restore solution from dataset jmat plus zbar and
fbar-adjoint from partially prereduced normal equations
on imat0.  enables computation of adjusts but not sigmas
for "reduced away" parameters; uncertainty of predict
cannot be calculated.
```


```fortran
ICT(77)= 0 no punch output of input data at end of program run
ICT(77)= 1 punch output of input data at end of program run so that
job can restarted at termination point with last adjusted
values of parameters if ict(1).gt.0
ICT(77).gt.1 write punch output to data set no. ict(77)
after every iteration plus do same as ict(77)=1
```


```fortran
ICT(78)= 0 no tapes are saved at end of least squares iteration
ICT(78)=positive   at end of least squares iterations 1 to ict(78),
inclusive, there is a pause with typewriter message
'remove and mount tapes as specified' for operator to
follow special instructions (except for last iteration)
```


```fortran
ICT(79)=-2 dummy observations not calculated each iteration nor
after convergence
ICT(79)=-1 dummy observations not calculated each iteration, but are
after convergence
ICT(79)= 0 dummy observations calculated each iteration, but not
after convergence
ICT(79)= 1 dummy observations calculated each iteration and after
convergence
no calculations after convergence if nothing adjusted (ict(1).le.0)
```


```fortran
JCT(79)= 0 no reintegrations before calculating dummy observations
after orbit fit convergence
JCT(79)= 1 reintegration of motion without partials after orbit fit
convergence to be used in calculation of dummy observations
if iabs(ict(79))=1
```


```fortran
ICT(80)=-1 input observation library tapes not used
ICT(80)= 0 input observation library tapes are used, program eats its
tail from iteration to iteration
ICT(80)= 1 input observation library tapes only are used to form the
normal equations for first iteration with no computation
of observed minus theory.
subsequent iterations same as ict(80)=0
```


```fortran
JDBDY0=initial epoch of n-body integration is midnight beginning of
day of day with julian day number jdbdy0 (if negative there is
checkpoint restart at the epoch -jdbdy0 unless
jdbdy0.le.-3000000) (if zero or -3000000 there is no
numerical integration, comparison of theory and observation
assumes motion is already on tape, but if initial conditions
are adjusted, jdbdy0 is set to positive value on second record
of tape so there will be reintegration on next least squares
iteration, whereas if no initial conditions are adjusted,
jdbdy0 is set to zero in the compar link so there will be no
reintegration on subsequent least squares iterations)
(jdbdy0.le.-3000000 is signal to compar link on first
iteration to override end time on tape by input jdbdy2)
```


```fortran
NPLNT(j)= planet number, j=1,numpln
1 mercury
2 venus
4 mars
5 jupiter
6 saturn
7 uranus
8 neptune
9 pluto
11-30  other natural planets,asteroids,satellites
31,... artificial space probes
-1,-2,-4,...,-9,-11,... rotation for planet iabs(nplnt)
3,10,-3,-10 do not exist in nplnt(j),j=1,numpln, imagined
to be associated with earth-moon barycenter, moon,
earth rotation, moon rotation
0 does not exist in nplnt(j),j=1,numpln, imagined to be
associated with sun
```


```fortran
JDEM0   = initial time for earth-moon barycenter integration
JDMN0   = initial time for moon integration
JDER0   = initial time for earth rotation integration
JDMR0   = initial time for moon rotation integration
JDPL0(j)= initial time for planet nplnt(j) integration, j=1,numpln
same logic applies for these initial times as for jdbdy0
```


```fortran
repeat=0  job ends at end of run with given input data (default)
repeat=1  job repeats at end of run with new input data
if the pep run has had a normal end
repeat=2  job repeats even on abnormal pep ending
```


```fortran
*start=600
integration of motion of earth, moon and planets about their
centers of mass with results written on magnetic tape
or disk
```


```fortran
*start=1000
comparison of theory and observation for observations of
sun,moon,planets,asteroids,satellites,stars and artificial
space probes by interpolating from motions on tape or disk.
calculate partials of observations with respect to
parameters to be adjusted and write observed minus theories
and partials on magnetic tape or disk
```


```fortran
*start=1200
form normal equations from subset of saved normal equations
and/or from observed minus theory and partials of
observations on tapes or disks.
solve normal equations, adjust parameters
```


```fortran
*start=1400
determine if iteration is to continue (if convergence is
obtained before iterat=ict(1), ict(1) is set equal to iterat
in subroutine adjust of analiz link. if coefficient matrix
of normal equations could not be inverted, ict(1) was set
equal to iterat-1 in subroutine snorml or xnorml of analiz
link to prevent least squares analysis from iterating
further.)
```


## Included Files

- `globdefs.inc`
- `bdctrl.inc`
- `crdbuf.inc`
- `fcntrl.inc`
- `inodta.inc`
- `namtim.inc`
- `timstf.inc`

## Arguments

- _Not available._

## Calls

- [analiz](analiz)
- [compar](compar)
- ebcdix
- [input](input)
- it
- [moon](moon)
- oprmsg
- pagset
- [planet](planet)
- plog0
- [prdict](prdict)
- [prterb](prterb)
- [punch](punch)
- [rotat](rotat)
- [suicid](suicid)
- [timdat](timdat)
- [timrit](timrit)
- timrtc

## Called By

- ...

## Notes

- ...
