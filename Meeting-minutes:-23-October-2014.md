_Attendees: Jared Aurentz, Anthony Austin, Asgeir Birkisson, Toby Driscoll
(Delaware), Behnam Hashemi, Hrothgar, Mohsin Javed, Hadrien Montanelli, Mikael
Slevinsky, Nick Trefethen, Kuan Xu._

## 1. Examples

Hrothgar: ode-nonlin/ModellingDiseases  
`http://www.chebfun.org/examples/temp/ModellingDiseases.html`  
(This example uses the new ODE IVP facilities, but Hrothgar
agreed to make it workable in the currently released Chebfun
so we can post the example.)

Montanelli: Periodic ODE eigenvalue problems  
`http://www.chebfun.org/examples/temp/FourierEigs.html`

Montanelli: Time-dependent PDE on a periodic interval  
`http://www.chebfun.org/examples/temp/FourierExpm.html`  
(The title will be changed to something less general.)


## 2. Additional Chebfun sessions

This Monday: Austin, Chebfun class diagram  
This Wednesday: periodic chebfuns  
Next Monday: Austin, examples of various Chebfun classes  
Next Wednesday: to be decided


## 3. Chebfun team 

Friday Week 4 (Nov 7), 1300-1415ish: Chebfun for MSc students session.
Hrothgar, Birkisson, and Trefethen have all expressed some interest.

Status of ICIAM minisymposia (Trefethen)

Status of Strathclyde minisymposia (Trefethen)

Trefethen will be speaking about Chebfun at Schlumberger in
Cambridge tomorrow.


## 4. V5 status and operations 

A hot fix has been added to the master branch warning users
of MATLAB R2014b that they may have trouble with graphics.
Meanwhile the R2014b chebsnake problem is about to be fixed and the
chebgui problem will be investigated.

Visit Nov. 27 by Jon Cherrie of MathWorks is confirmed.
Fox Tayler room is reserved for 2-6 pm.
Key items to discuss with him: (a) speed, (b) R2014b graphics.

Most people have set up v4/v5 toggles to make speed comparisons easy.

v5.1 release (including ODE IVPs and trigfuns): we agreed to aim to release
before Christmas.  Well before that, the new ODE IVP features
will go into the development branch in the next week or two,
even though chebgui is not yet fully ready for that.

The Guide: how shall we configure things now that there is
a chapter on trigfuns?  Also likely to come along: a chapter
on solving PDEs in Chebfun2.  The proposal as agreed: we will insert trigfun
chapter as Chapter 11, and adjust references to Chaps 11-15
accordingly.


## 5. Research topics

Mikael Slevinsky gave us a demonstration of
ApproxFun, the Chebfun-like system written in Julia by Sheehan
Olver.  A presentation by Olver on ApproxFun can be found at
http://www.maths.usyd.edu.au/u/olver/talks/ApproxFun.pdf.

Notes on installing Julia:
www.julialang.org is the website. Makes available pre-compiled binaries in many platforms
https://github.com/JuliaLang/julia is the GitHub page. Has platform-specific instructions on compiling the bleeding-edge binaries.

To use IJulia:
Ensure you have python and ipython. Then, in Julia, type Pkg.add("IJulia") to git the package.

Similarly, Pkg.add("ApproxFun") installs the ApproxFun package.


## Meetings next week

Mon Oct 27, 3:00-3:45: "Get-up-to-speed presentation"  
Wed Oct 29, 3:00-4:30: "Exploring Chebfun as users"  
Thu Oct 30, 3:30-4:45: weekly team meeting (with Driscoll)
