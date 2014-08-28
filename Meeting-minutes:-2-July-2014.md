_Attendees: Anthony Austin, Asgeir Birkisson, Niall Bootland, Hrothgar,
Mohsin Javed, Hadrien Montanelli, Alex Townsend, Nick Trefethen,
Grady Wright, Kuan Xu._


1. **CHEBFUN TEAM**

  - Nick Hale's Wilkinson Prize nomination has gone in.
    We may hear one way or another in November.
  - Alex Townsend's viva was this morning.
  - Mikael Slevinsky's thesis defense was also today (U. of Alberta).
  - Jared Aurentz also successfully defended his thesis the
    next day (Washington State U.).
  - Grady Wright leaves tomorrow morning.

2. **EXAMPLES**

   ode-linear/OrderStars (Trefethen)
  
   Townsend will take a look to see if it can be tuned up.

3. **V5 STATUS AND OPERATIONS**

   Hrothgar showed analytics about web hits.  200 a day is typical,
   with more like 400 in the days right after v5 release.  Somehow Google
   has determined that 87% of our visitors are male.

   Staying on top of things in the post-Hale era:
   - Pull requests: these seem to be going ok.
   - Responding to help queries: we don't yet have much diversity here.

   Discussion of Chebfun improvements on people's minds (see item 7)
   -  Trefethen: plotting small Cheb coeffs properly
   -  Wright: Fourfun/Chebfun casting decisions and implementations
   -  Xu: evaluation of chebfuns via nonuniform FFT (but it is not
      clear whether this would gain us much in practice)
   -  Hrothgar: reinvention/extension of chebmatrices and related structures
   -  Birkisson: making ultraspherical discretizations fast again
   -  Birkisson: fixing the convergence problem at end of Newton iterations
   -  Driscoll: improvements to PDE15s (adaptivity, nondissipative problems)


4. **FOURFUN PROGRESS AND DIRECTIONS**

   - Guide chapter: Wright plans to draft something
   - SIURO paper by Platte's student Kristyn McLeod


5. **BIRKISSON: UNIFYING CHEBFUN IVPs AND BVPs**

   Birkisson showed a surprisingly advanced prototyping of ideas for
   automaticaly converting ODEs to first-order form so they can be
   solved by ODE113 or ODE15S.  The aim is for u = N\f to solve an
   initial-value problem as an initial value problem, and his prototype
   seems already well on the way to achieving this.  This 
   development is needed before we can write a book on "Solving
   ODEs in Chebfun".  (See item 7.)

6. **NEXT MEETING**

   Trefethen will be away next week.  There will be a meeting at 3:15 Wed.,
   and Hrothgar will oversee the agenda.  Javed and Hrothgar
   may possibly have research topics to discuss.  In our new
   post-release era, the preference should be for one leisurely
   discussion over two hurried ones.

7. **CHEBFUN DESIGN DOCUMENTS**

   Trefethen stated the view that in this post-release era, with so
   many substantial algorithmic/mathematical/software issues involved
   in the Chebfun enterprise, we should be more deliberative about
   how we do things than in the past, especially the astonishing
   last few months.  In particular he would like written design
   documents to play a role in what we do.  Consider questions like

   - design of the constructor
   - meaning and use of epslevels
   - casting of fourfuns to chebfuns
   - when to use an IVP than BVP solver, and how to achieve it
   - enabling users to compute easily with block operators 

   The time has come to be more scientific about how we make decisions
   on such matters.  Fast experiments are always fine -- but fast big
   decisions are not so fine.

   Trefethen proposes that we initiate a new concept of
   Chebfun Design Documents, so that big issues can be discussed
   more carefully without relying so much on oral memories.  These
   do not have to fit a single pattern; they don't have to cover
   everything; they don't have to be definitive.  Hopefully we
   will find them exciting to develop once we get the
   habit of them.  Birkisson's demo today took the form of 
   a Chebfun file that could probably be converted to such a
   document via PUBLISH without too much work.  
   
   The documents should be numbered consecutively.  There have been
   some such documents in the past, but let's start now with #1.
   It is likely that before long, if not immediately, we will decide
   that these should be posted at our web site.
