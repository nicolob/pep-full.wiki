# `peptic`

**Type:** subroutine

**Defined in:** `peptic.f`

**Definition:** `subroutine PEPTIC(input,print,output,nword,title,nstop,lend)`

**Author:** revised

**Created:** March 1975

## Revision History

- tf revised march 1975      -- error is set to 0 in this routine each
- t.forni  march 1975  modified this routine so that
- modified 1978 aug. - interfaced with * commands and external

## Description

```fortran
the input arguments are--
-- input, print, and output, which are the
numbers of the input unit, the print and the output units.
-- the title and its length, nword
tf revised march 1975      -- nstop which is pep's input error count
which causes a stop at the end of the input link for nstop.gt.0
tf revised march 1975      -- error is set to 0 in this routine each
time this routine is entered and counts errors detected by this
routine.  nstop is updated.
```


```fortran
*end or eof may define the end of any input sub-stream
n.brenner/r.reasenberg  5/74  subroutine peptic
pep translator of input controls
program to replace symbolic names delimited by / with given
translation strings.
```


```fortran
*diction  defines the start of a dictionary building
sequence of cards.  each such card has a name (column 1
thru 8) and a length (column 10,11 ),  it may have an
alpha string (of length = len bytes) starting in column 13.
if len is zero, the alpha string is the name of a previously
defined dictionary entry.  if len is negative, the aplha string
is on the next card and has length -len.
format(a8,i3,1x,8a8,a4)
```


```fortran
one blank card ends the non-namelist input streams except for
dltred which requires two blank cards in a row, except that the
very first card being blank ends dltred stream.  a card is
considered to be blank if the first 16 columns are blank.
at the end of each sub-stream either two blank cards or '&end'
is written on 'output' for good measure.
```


```fortran
t.forni  march 1975  modified this routine so that
old input stream will always work with no extra cards
modified 1978 aug. - interfaced with * commands and external
source files for input
```


```fortran
lend indicates what is considered the end of a particular
input stream
for  lend=-1    an end of file  or  *end card (not used as yet)
for  lend= 0    an  &end  anywhere in cols 2 thru 80
for  lend= 1    1 blank card
for  lend= 2    2 blank cards in a row, except that the very first
card being blank ends the stream
note:  a card is considered to be blank if the first 16
columns are blank.  this is only tested when lend=1,2
```


```fortran
scan the card for delimiters flanking a symbol of up to 8 long
if such is found, blank it out and cover it up with the translate
string from the dictionary, which is placed starting at the first
delim and going as long as it is, covering up stuff on the card
```


## Included Files

- `crdbuf.inc`
- `nmlchrdt.inc`

## Arguments

- `input`
- `print`
- `output`
- `nword`
- `title`
- `nstop`
- `lend`

## Calls

- decodi
- movebl
- mvc
- nmlfix
- peptin

## Called By

- ...

## Notes

- ...
