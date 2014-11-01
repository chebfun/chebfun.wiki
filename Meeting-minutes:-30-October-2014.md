_Attendees: Jared Aurentz, Anthony Austin, Asgeir Birkisson, Toby Driscoll (Delaware),
Behnam Hashemi, Hrothgar, Mohsin Javed, Hadrien Montanelli,
Mikael Slevinsky, Nick Trefethen, Kuan Xu._

## 1. Examples

Driscoll raised the issue that the web site no longer offers us
an option for searching Examples.  Hrothgar will look into this.

Slevinsky: Floquet theory of periodic linear systems  
http://www.chebfun.org/examples/ode-linear/Floquet.html.  
The question arose how this relates to Wronskians and whether
a short comment ought to be added.  Slevinsky will look into
this.

We used to have an example involving the monodromy matrix.
Driscoll and Hrothgar will track down what happened to this and
see if it can be reborn in v5.

Montanelli: Nonlinear Periodic ODE  
http://www.chebfun.org/examples/temp/FourierCollocationNonLin.html


## 2. Additional Chebfun sessions

This Monday: Austin, Chebfun class diagram (2)  
This Wednesday: singularities and infinite intervals  
Next Monday: TBA  
Next Wednesday: Chebfun2

## 3. Chebfun team 

Friday Week 4 (Nov 7), 1300-1430: Chebfun for MSc students session:
Hrothgar, Birkisson, and Trefethen.  It was agreed that once again
we will focus on (a) general computation with functions,
(b) ODEs (very useful for MSc students), and (c) Chebfun2
(potentially an attractive topic for theses). This is the text from
last year's session at end of this agenda:

> MMSC students -- we're looking forward to seeing
> you tomorrow 1100-1230 in L6 for a taste of Chebfun,
> which is a Matlab-based software package
> that lets you do continuous analogues of Matlab's
> discrete operations to 15-digit precision.  Chebfun is
> the world's simplest way to compute roots, extrema, integrals,
> and solutions to ODE boundary value problems -- a
> decidedly useful tool for many MSc theses.
> 
> Please bring your laptop so you can play along. Best of all
> would be if you can install Chebfun in advance.  To do this,
> paste the following code into your Matlab command window:
>
>     unzip('http://www.chebfun.org/download/chebfun_v4.2.2889.zip')
>     cd chebfun_v4.2.2889, addpath(fullfile(cd,'chebfun')), savepath
> 
> We're going to show you 1D functions, ODEs,
> and a little of 2D functions. 
> 
> Nick Trefethen, Toby Driscoll, Alex Townsend, Nick Hale,
> and the rest of the Chebfun team.

Status of ICIAM minisymposia (Trefethen): no new developments

Status of Strathclyde minisymposia (Trefethen): no new developments

Trefethen spoke about Chebfun at Schlumberger in Cambridge Oct 24.


## 4. V5 status and operations 

Hacking session 1, on ODE IVPs: Birkisson is in charge of fixes
(which probably won't appear on the tracker since the
ODE IVP work is still a branch)

Hacking session 2, on periodic Chebfun:
Montanelli and Javed are in charge of
fixes (and may file some issues along the way)

Hacking session 3, on unbounded intervals and
singularities: Xu is in charge of fixes (and may file
some issues along the way)

Austin's "Chebfun v5 software architecture" writeup -- our
first substantial "developer document".
After the meeting, this was put in our shared Dropbox directory, and
after a day for comment, it will be posted on the wiki.

Visit Nov. 27 by Jon Cherrie of MathWorks is confirmed.
Fox Tayler room is reserved for 2-6 pm.
Items to discuss with him: (a) speed, (b) R2014b graphics,
(c) Chebfun software architecture.

v5.1 release (including ODE IVPs and trigfuns): we still aim to release
before Christmas.  Well before that, the new ODE IVP features
will go into the development branch in the next week or two,
even though chebgui is not yet fully ready for that.
Hrothgar has been reviewing code for Birkisson.

Status of trigfun-related sections of the Guide:
Hrothgar has renumbered the chapters as agreed.  This won't
appear on the web until the v5.1 release.


## 5. Research topic

Trefethen in collaboration with Hashemi: 
beginning to think again about the constructor and epslevels.  
See `discussion_documents/14-constructorOcto30_2014.pdf`.
We spent about 40 minutes discussing this at some length,
and the group made many suggestins and additions to
the document, which will be amended accordingly.

Everybody is encouraged to produce ideas and explore.  
Hrothgar and Aurentz expressed possible interest
in joining Hashemi and Trefethen in this endeavor.

Driscoll mentioned that there may be a relevant literature
on achieving target accuracy in variable precision environments.

Austin echoed Hale's view that we should revisit Bornemann's
original idea that a Chebfun should contain, stored separately
and independently, a few terms of the noisy tail.

The question of whether ODEs should have special plateau
detecting strategies came up several times.  Currently they do
(`plateaucheck`)
and since ODE calculations are slow, there seems to be a good
case for this.  On the other hand one could argue that this is
merely an example of a function whose evaluations are slow.