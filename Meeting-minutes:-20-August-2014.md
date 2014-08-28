_Attendees: Anthony Austin, Asgeir Birkisson, Niall Bootland, Toby Driscoll, Amy Guyomard,
Mohsin Javed, Hadrien Montanelli, Kuan Xu._

1. **EXAMPLES**

    No examples this week.


2. **CHEBFUN TEAM**

    We'll have three new postdocs arriving in October.  As Helen Taylor reported in
    an e-mail earlier, there's going to be some reshuffling of offices.  We should
    try to see if it's possible to keep the "Chebfun office" (currently occupied by
    Austin, Hrothgar, Javed, and Montanelli) in one piece.


3. **V5 STATUS AND OPERATIONS**

    Montanelli reports that collocFour is now working, including nonlinear
    problems.  Systems have not been implemented yet but are a work-in-progress.

    The question was asked about what to do if a user tries to solve an ODE with
    collocFour but supplies the right-hand side with a chebfun based on chebtech.
    For the time being, at least, the decision was made to resolve this by casting
    the RHS to one based on Fourier technology.

    Hale (not present) has introduced conv(f, g, 'same'), which returns the part of
    the result which lies in the same domain as the input functions (which are
    required to have identical domains for this syntax).  This functionality
    mirrors that of MATLAB's built-in conv which has a flag of the same name.  The
    name 'samedom' was proposed as a more descriptive alternative, but we decided
    to stick with 'same' for convenience and because it follows MATLAB.

    The v5.0.1 release is very near ready to go.  The only major item left is the
    chebcoeffs/fourcoeffs format conversion discussed in the last meeting.  All
    coding for this has done.  Montanelli is reviewing it and anticipates being
    done sometime on Thursday afternoon.  We have decided to push the release back
    to Friday to accommodate this.

    Birkisson raised the question about how we should announce the new release.  We
    will certainly need to update the website, but we decided that this was too
    minor to send to NA-Digest.

    Austin has agreed to write an example demonstrating some of the new features of inv().


4. **RESEARCH TOPICS**

    Driscoll indicates that he will have something to show for 3D soon.


5. **NEXT MEETING**

    Tentatively scheduled for Wednesday, August 27, 2014 from 1515-1630 as usual,
    though Driscoll now has conflicts with this time-slot.
