_Attendees: Anthony Austin, Asgeir Birkisson, Niall Bootland, Toby
Driscoll (Delaware), Amy Guyomard, Nick Hale (Stellenbosch),
Hrothgar, Mohsin Javed, Alex Townsend, Nick Trefethen, Kuan Xu._


1. **EXAMPLES**

   new section added to "CF approximation 30 years ago" (Trefethen & Javed)
   approx/CF30.m.  The 28-years-old code runs perfectly.
  
   "Chebfuns of noisy functions with discontinuities" (Trefethen)
   approx/NoisyNonsmooth.m
   This example is about how one can deal with noisy functions in
   Chebfun, and it recommends use of the `eps` parameter.  Hale raised
   as an alternative possibility the use of 
   f = chebfun(ff, 'happinesscheck', 'plateau'), which, unlike `eps`, does
   not presuppose that you know the noise amplitude.  Trefethen will explore.


2. **CHEBFUN TEAM**

   ICIAM Beijing (Aug 10-14 2015) minisymposium deadline: 30 Sept.
   Likely Chebfun participants (Birkisson is also a possibility):

   Guettel: "Stable rational deferred correction with arbitrary time steps"
   Nakatsukasa:
   Noferini: "Stability of rootfinding in the Chebyshev and other 
               orthogonal bases"
   Olver:
   Trefethen:
   Wright:
   Xu: "Rectangular differentiation matrices: construction,
        properties, and applications"

   We have posted a news item soliciting further volunteers.
   Matteo Icardi of KAUST has responded expressing interest in giving
   a talk related to "Bayesian updates for inverting model parameters of
   1-dimensional multiphase porous media flow given experimental and
   high-resolution reference solution data"

   Hrothgar will tweet about ICIAM.  Trefethen will coordinate our
   minisymposium proposal.
  

3. **V5 STATUS AND OPERATIONS**

   Chebfun Trac server update (Austin/Hale/Birkisson).  About 10 of
   the 60 issues on the Trac server have been added as issues on GitHub.
   The rest will be allowed to fade away.

   There was discussion of a new release in view of many small improvements
   and fixes that have been made, and it was agreed to release V5.0.1
   after we have reconfigured the nightly tests to include Guide, Examples,
   and ATAP.  Austin will take care of this, though not necessarily in a
   matter of days.
  

4. **RESEARCH TOPICS**

   Birkisson gave an online presentation of his work (joint with Driscoll)
   on path-following with chebops, which is in part an import of some v4
   ideas to v5.  Bifurcation curves can be traced very nicely.
   He focussed on two examples: Bratu equation and nonlinear pendulum.
   He agreed to make the first of these into an Example, first replacing
   its use of MATLAB data-fitting by the "equi" ("Funqui") option in Chebfun.

   Javed presented his first two draft chapters, chapters 2 and 3,
   of "FATAP", a reworking of the ATAP book for Fourier rather than
   Chebyshev mathematics.  There was enthusiasm about this project.

   Javed talked about a WRONSKIAN command.  Trefethen urged the group
   that when new features are added at user-level, we should usually 
   discuss them as a group so that most of us get a chance to comment
   on usability, help text, calling sequence, etc.  At some point
   we should have such a discussion of WRONSKIAN.

   Townsend / Hale talked about the CHEBFUN.DCT command they have been
   working on, which will implement many of the different flavors
   of discrete Fourier transform.  Speaking in general, we are not
   entirely satisfied with where we put such user-level methods --
   the trunk seemed wrong in this case because "DCT" would too easily
   clash with other codes, but we have not agreed to create a
   "utilities" class.


5. **NEXT MEETING**

   30 July at 3:15 BST.  Birkisson will be in Iceland: this may be
   our first meeting with three remote connections.
