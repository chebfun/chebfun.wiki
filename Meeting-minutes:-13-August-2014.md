_Attendees: Anthony Austin, Asgeir Birkisson (Iceland), Niall Bootland, Amy
Guyomard, Mohsin Javed, Hadrien Montanelli, Nick Trefethen, Kuan Xu._


1. **EXAMPLES**

    Trefethen: logistic equation (Logistic2.m in the dropbox)


2. **CHEBFUN TEAM**

    Trefethen: talks last week in Korea.  The pdf file for the software
    talk will be posted.  The Oxford team saw this talk yesterday.


3. **V5 STATUS AND OPERATIONS**

    The Maths Inst's web site is probably freezing for a fortnight the
    day after tomorrow.

    Nightly testing of ATAP/Guide/Examples is now operational (Austin).
    After a few days of sorting things out by Austin & Hale, all is now
    working smoothly.

    Status of Trefethen/Birkisson/Hrothgar/Xu committee on the developer
    side of Chebfun: no big developments, but Xu showed some very
    interesting material related to OpenFOAM and their "unsupported
    user repository".  It was agreed that it would be good to consider
    such a thing for Chebfun, but that we'd have to consider carefully,
    and among other things keep our eyes on licensing/copyright issues.
    The OpenFOAM project also has a big training program, with many events
    per year that cost a good deal of money to attend.

    Grady Wright has asked for somebody to volunteer to address #992:
    "Why does CHEBCOEFFS() return a row vector?"  Montanelli and Javed have
    agreed to address this.  There was however a considerable discussion,
    whose conclusion was this:

    1.  Before the v5.0.1 release, Montanelli and Javed will change
        user-level commands, notably CHEBCOEFFS, so that (a) the output is
        columns, not rows, and (b) the columns start at degree zero, not degree
        maximum.  (There may be implications for the Chebfun Guide -- they
        will liaise with Trefethen to make sure these get caught and fixed.)

    2.  At developer level, the chebtechs already use columns, but they
        go from top degree down to zero degree.  We will change these too,
        but not in time for v5.0.1 since it may be a bigger job.  Other codes
        like RATINTERP may also have to change.  Xu has volunteered to do
        this and Austin has volunteered to review the result.

    Proposal to change
    FOURPOLY/FOURPTS/FOURCOEFFS/FOURSTRIPPLOT/"FOURFUN"/"FATAP" to
    TRIGPOLY/TRIGPTS/TRIGCOEFFS/TRIGSTRIPPLOT/"TRIGFUN"/"TRIGATAP"
    (Trefethen, Javed, Montanelli -- issue #1102).  We did not reach
    a consensus on this and have decided not to make a change in time
    for v5.0.1.  However, the issue is still alive and we would hope
    to reach consensus in the upcoming weeks, while periodic chebfuns
    are still new enough that there is not yet a lot of "user inertia".
    The concern throughout the discussion is that some things seem clearly
    better with "TRIG" than "FOUR", while for others it is the reverse;
    yet we would like consistency.

    Proposed DIFFMAT API (Xu).  This was shown to the group and looked very
    nice: we agreed that the code should be included in v5.0.1 (notably
    because Trefethen will be using DIFFMAT constantly in the course he's
    teaching at NYU starting Sept. 1).  There was discussion about a part
    of the code that currently uses explicit formulas where Hale would
    prefer projection matrices: a somewhat unusual situation in that two
    authors disagree about which approach is better.  The consensus was
    that in view of such disagreement, the explicit formulas should not be
    deleted from the code; both Hale and Xu are free at a later date to
    attempt to persuade the Chebfun team that one or the other algorithm
    is inferior and should be discarded.  There was also a consensus that
    we should not offer two options to users (with a flag) for the moment,
    as the issue is too arcane to distract users with for the moment.


4. **RESEARCH TOPICS**

    Bootland: exponential integrator codes for kdv.m and ks.m

    Javed: Polynomial CF as an initial guess for polynomial REMEZ


5. **NEXT MEETING**

    The next meeting will be August 20, with Austin as chair (Trefethen
    will be away on holiday).  A major agenda item will be the v5.0.1
    release.
