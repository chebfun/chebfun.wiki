_Attendees: Anthony Austin, Asgeir Birkisson, Niall Bootland, Toby
Driscoll, Amy Guyomard, Nick Hale, Hrothgar, Mohsin Javed,
Alex Townsend, Nick Trefethen, Kuan Xu._


1. **EXAMPLES**

   Padua points in Chebfun2 (Hale and Townsend) [approx2/PaduaPoints]
   Black-Scholes PDE using operator exponential (Driscoll) [pde/BSExponential]
   Smooth functions of compact support (Trefethen) [approx/SmoothCompact]
   CF approximation 30 years ago (Trefethen) [approx/CF30]

   As of today we have 154 examples online.


2. **CHEBFUN TEAM**

   ICIAM Beijing (Aug 10-14 2015) minisymposium deadline: 30 Sept.
     At present, Trefethen and Xu expect to attend; others not sure.
     Trefethen will contact some other team members to see about
     interest in a minisymposium.  We may also decide to put a
     query about this on our web site.


3. **V5 STATUS AND OPERATIONS**

   Should we close down the Chebfun Trac server? (Austin/Hale)
   The decision was made to put up the v4 code on GitHub (Austin).
   As for the tracker, Austin and Birkisson will look over the
   50-or-so v4 issues and decide what should be done.  If they
   think the whole team should look over these, they will let us know.

   Problem with computing/plotting small coefficients (Trefethen).
   Examples: approx/FourierBasedChebfuns, approx/FourierCoefficients,
             cheb/ChebyshevCoefficients.

   Try e.g. `plotcoeffs(chebfun('exp(x)./(1+10000*x.^2)'))`.
   There are two interlocking issues:
     1. SIMPLIFY sets small coeffs to zero, *not* just in the tail
     2. PLOTCOEFFS changes zeros to nonzeros

   So far as the group is aware, there should be no obstacles to changing (1)
   and (2).  Trefethen will explore this.


4. **RESEARCH TOPIC**

   Townsend: speeding up HERMPTS

   By using asymptotic formulas related to the JACPTS method,
   he has been able to accelerate things by a factor of ~30.
   Similar methods may work for LAGPTS.
   
   There is a question of what the relevance of nodes and weights
   to actual computation for large n may be, in view of the
   exponential weighting factors.  To be considered.


5. **IMPROMPTU DISCUSSION**

   Driscoll raised the question of attracting developers.  Should
   we be doing something?  

   Birkisson recommended that input from statisticians in particular
   should be useful.


6. **NEXT MEETING**

   30 July at 3:15 BST.
