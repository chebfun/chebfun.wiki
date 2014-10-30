_Attendees: Jared Aurentz, Anthony Austin, Asgeir Birkisson, Toby Driscoll (Delaware),
Behnam Hashemi, Hrothgar, Mohsin Javed, Hadrien Montanelli,
Mikael Slevinsky, Nick Trefethen, Kuan Xu._

## 1. Examples

Slevinsky: Floquet theory of periodic linear systems  
http://www.chebfun.org/examples/ode-linear/Floquet.html

Montanelli: Nonlinear Periodic ODE  
http://www.chebfun.org/examples/temp/FourierCollocationNonLin.html

## 2. Additional Chebfun sessions

This Monday: Austin, Chebfun class diagram (2)  
This Wednesday: singularities and infinite intervals  
Next Monday: TBA  
Next Wednesday: Chebfun2

## 3. Chebfun team 

Friday Week 4 (Nov 7), 1300-1430: Chebfun for MSc students session:
Hrothgar, Birkisson, and Trefethen.  This is the text from last year's
session at end of this agenda:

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

Status of ICIAM minisymposia (Trefethen)

Status of Strathclyde minisymposia (Trefethen)

Trefethen spoke about Chebfun at Schlumberger in Cambridge Oct 24.


## 4. V5 status and operations 

Hacking session 1: Birkisson is in charge of fixes
(which probably won't appear on the tracker since the
ODE IVP work is still a branch)

Hacking session 2: Montanelli and Javed are in charge of
fixes (and may file some issues along the way)

Hacking session 3: Xu is in charge of fixes (and may file
some issues along the way)

Austin's "Chebfun v5 software architecture" writeup -- our
first substantial "developer document".

Visit Nov. 27 by Jon Cherrie of MathWorks is confirmed.
Fox Tayler room is reserved for 2-6 pm.
Items to discuss with him: (a) speed, (b) R2014b graphics,
(c) Chebfun software architecture.

v5.1 release (including ODE IVPs and trigfuns): we agreed to aim to release
before Christmas.  Well before that, the new ODE IVP features
will go into the development branch in the next week or two,
even though chebgui is not yet fully ready for that.

Status of trigfun-related sections of the Guide.


## 5. Research topic

Trefethen in collaboration with Hashemi:  
beginning to think again about the constructor and epslevels.  
See `dicsussion_documents/14-constructorOcto30_2014.pdf`.


## 6. Meetings next week

Mon Nov 3, 3:00-3:45: "Get-up-to-speed presentation"  
Wed Nov 5, 3:00-4:30: "Exploring Chebfun as users"  
Thu Nov 6, 3:30-4:45: weekly team meeting (with Driscoll)