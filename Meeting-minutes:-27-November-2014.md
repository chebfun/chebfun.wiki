
_Attendees: Jared Aurentz, Anthony Austin, Asgeir Birkisson, Behnam Hashemi,
Hrothgar, Mohsin Javed, Hadrien Montanelli, Mikael Slevinsky, Nick Trefethen,
Kuan Xu.  Visitor: Jon Cherrie of MathWorks UK. (Toby Driscoll was unavailable
because of USA Thanksgiving.)_

## 1. Chebfun team

New postdocs Aurentz, Hashemi, and Slevinsky were introduced
to Cherrie.

The July ICIAM minisymposium proposal (Guettel and Trefethen) was
approved and submitted to the ICIAM web site the next day.
Details at end of these minutes.

## 2. Presentations

_Montanelli_: periodic Chebfuns with "trig".

_Birkisson_: ODE IVPs (e.g. Lorenz demo in Chebgui).  
Cherrie made the suggestion, could chebops take string inputs just
like Chebgui, leveraging the extensive parsing work that Birkisson has
already done?
This was later readily implemented by Birkisson and looks like
an extremely appealing simplification for users.  Following a suggestion
of Slevinsky, we expect to allow backticks to be used in
place of primes to represent derivatives
in such strings, since primes would always have to be doubled.

Cherrie suggested that Chebgui could export directly to the
MATLAB editor.  He also suggested that its blue boundary colors are a bit
distracting.  We decided later to replace them with dark grey.

An ODE question came up: is `ode15s` really better than `ode113`
for stiff problems?  If so, we should find an illustration. 

_Hrothgar_: `cheb.gallery`  
It was agreed to change numerical to string input (and thereby
drop the quasimatrix option), following the
existing MATLAB `gallery` command, and that there should be separate
`cheb.gallery`, `cheb.gallerytrig`, and `cheb.gallery2` commands.
Shortly after the meeting Hrothgar set these up.
Following this pattern, in principle there should also one day be
`cheb.gallery2v`, `cheb.gallery2trig`, and `cheb.gallery2vtrig`.

_Trefethen_: `rule3.m` for `choptest.m`.  
(In the dropbox: `...constructors_and_scaling/choptests`.)  
Subsequent experiments with Hashemi show that `rule3`, though it
chops generally at better places than the existing Chebfun constructor,
is not yet quite right.

## 3. V5 status and operations 

The most important thing is that Birkisson, Hrothgar, and Montanelli
undertook to get ODE IVPs (but not yet Chebgui) into the development
branch within a day or two. 

The status of v5.1 release was reviewed, to happen in the next two weeks:  
- periodic functions (Javed)  
- ODE IVPs and updated GUI (Birkisson)  
- gallery (Hrothgar)  
- updated Guide (Trefethen)  
- release mechanics (Austin)  
- web updates (Hrothgar)  
- NA Digest (Trefethen)  
- Twitter and Facebook (Montanelli)

_Austin:_ update on last week's tracker issues review.   As of
this moment 3 out of 7 pull
requests are finished, 2 are in the pipeline, and 2 are untouched.

## 4. Topics other than speed discussed with Cherrie

_Hrothgar_ reviewed our website, tracker, etc.,
including (i) Examples search function and wiki with its
(ii) class diagram and (iii) online minutes  

A proposal came up: can we put the GitHub logo at the top of
our web page as a link to the repo?  Hrothgar later did this.

_Birkisson:_ R2014b graphics, including Chebgui demo.  
Hashemi has drawn our attention to Loren Shure's blog posts.  
Cherrie has drawn our attention to  
`http://uk.mathworks.com/matlabcentral/fileexchange/46581-r2014b-graphics-update-tools`

Should Chebfun v4 be removed from the File Exchange?  It is distressing
that although v5 has been out for five months, 3 times as many users
are downloading v4 than v5 from the File Exchange.  On the other hand
it would be a shame to break a lot of links and lose good publicity
and good reviews.  We discussed this
matter with Cherrie and he volunteered to consult with others
at MathWorks to see what the best solution might be.  It would seem
good if we could keep the v4 page still there, but have its download
button by default send users to v5 instead.  Most users, presumably,
won't read very carefully but will just hit the first download button
they see.

We also discussed MathWorks' new online collection of "MATLAB Examples".
Cherrie explained that this is some months old and is based on
an automated search of PUBLISHed pages.  Were MATLAB Examples instituted
in imitation of Chebfun Examples?  We are not sure.  

## 5. Main topic of discussion: Chebfun speed

We spent a fascinating 90 minutes or so discussing  various
speed issues with Cherrie.
Among the starting points for this discussion were
tracker issue #1130, which collects examples
where v5 is at least 3 times slower than v4.  Here are four
extreme examples, assuming `x = chebfun('x')`.
Suppose you run the code

```
tic, for j = 1:100, x+x; end, toc  
tic, for j = 1:100, horzcat(x,x); end, toc  
tic, for j = 1:100, isequal(x,x); end, toc  
tic, f = round(20*exp(x))/20; toc
```

You get:

v4 times in secs: 0.19, 0.07, 0.04, 0.32  
v5 times in secs: 0.61, 0.90, 0.60, 17.9

Mostly we concentrated on `x+x` as the most generic-looking
of these bad cases.  Cherrie made a number of fruitful
suggestions, and Austin in particular has been following up on
these since the meeting.  Austin notes:

* By replacing calls to `get` with dedicated accessor functions for the
properties of interest, he reduced the factor by which v5
`plus` is slower than v4 from about 3.25 to about 2.45.

* By further combining the accesses to `vscale` and `epslevel` into a
single function, he was able to further improve the slowdown factor to 1.6.

* By even further removing several calls to `isempty`, he was able to
improve the slowdown factor to about 1.25. 

There is much to be done before these and other ideas can be
fully worked into the v5 software (not least, making sure
everything works for array-valued chebfuns as well as
scalar), but it seems clear that the
meeting with Cherrie is going to lead to significant speedups.

## 6.  Next meeting

Thursday 4 December, 1530-1645.

\  
————————————————————————————————

### NUMERICAL COMPUTATION WITH FUNCTIONS AND CHEBFUN

A three-part minisymposium for ICIAM 2015

Organizers:

Dr. Stefan Guettel  
School of Mathematics  
University of Manchester  
Manchester M13 9PL, UK  
stefan.guettel@manchester.ac.uk  
0044 161 275 5849

Prof. Lloyd N. Trefethen  
Mathematical Institute  
University of Oxford  
Oxford OX2 6GG, UK  
trefethen@maths.ox.ac.uk  
0044 1865 615317

#### Abstract:

A recent theme in algorithms and software is efficient numerical
computation with functions in a manner that "feels symbolic" since
the accuracy is high and underlying discretizations (Chebyshev,
Fourier,...) are hidden from the user.  Projects of this kind
include Chebfun, pychebfun, ApproxFun, and PaCAL.  A pervasive theme
in this work is the use of continuous analogues of familiar discrete
mathematical objects and algorithms.  This minisymposium will
present new developments in the areas of (1) differential and
integral equations, (2) working with functions, and
(3) rootfinding and linear algebra.

#### PART 1: DIFFERENTIAL AND INTEGRAL EQUATIONS

Nick Trefethen, University of Oxford  
trefethen@maths.ox.ac.uk  
"Solving ODEs with Chebfun and Chebgui"

Kuan Xu, University of Oxford  
xuk@maths.ox.ac.uk  
"Rectangular differentiation matrices"

Sheehan Olver, University of Sydney  
sheehan.olver@sydney.edu.au  
"Ultraspherical spectral methods for PDEs"

Mikael Slevinsky, University of Oxford  
slevinsky@maths.ox.ac.uk  
"Computing smooth solutions of hypersingular integral equations"

#### PART 2: WORKING WITH FUNCTIONS

Behnam Hashemi, University of Oxford     
hashemi@maths.ox.ac.uk  
"The Chebfun constructor: where to chop a Chebyshev series?"

Hadrien Montanelli, University of Oxford    
montanelli@maths.ox.ac.uk  
"Numerical computation with periodic functions"

Mohsin Javed, University of Oxford  
javed@maths.ox.ac.uk  
"Remez and CF digital filtering and approximation in Chebfun"

Matteo Icardi, King Abdullah University of Science and Technology  
mat.icardi@gmail.com  
"Bayesian updates for multiphase Darcy models"

#### PART 3: ROOTFINDING AND LINEAR ALGEBRA

Stefan Guettel, University of Manchester  
stefan.guettel@manchester.ac.uk  
"Rational deferred correction with arbitrary time steps"

Jared Aurentz, University of Oxford  
aurentz@maths.ox.ac.uk  
"Fast and stable computation of roots of polynomials"

Yuji Nakatsukasa, University of Tokyo  
nakatsukasa@mist.i.u-tokyo.ac.jp  
"Linearizations for computing roots of rational functions"

Vanni Noferini, University of Manchester  
vanni.noferini@manchester.ac.uk  
"Stability of rootfinding in Chebyshev and other orthogonal bases"
