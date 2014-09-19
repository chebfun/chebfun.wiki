_Attendees: Jared Aurentz, Asgeir Birkisson, Toby Driscoll (Delaware), Hrothgar,
Mohsin Javed, Hadrien Montanelli, Nick Trefethen (NYU), Kuan Xu._


1. **EXAMPLES**

  [Compacting colloids in a centrifuge using pde15s](http://www.chebfun.org/examples/temp/CompactingColloids.html),
  contributed by Julia Schollick and Rob Style.
  Trefethen will copyedit and send the result to Hrothgar.


2. **CHEBFUN TEAM**

  Jared Aurentz is in town briefly.  He will arrive properly around 
  September 27, and on October 1 we expect Behnam Hashemi
  and Mikael Slevinksy, unless visa issues cause delays.

  Motivated partly by these new arrivals, we agreed to organize
  two series of special events for those Chebfun team members at Oxford:

  - **Get-up-to-speed presentations** _(45-minute slot, for 4 or 5 weeks at least)_

    Presentations (hopefully already in existence in many cases)
    on various topics, e.g. Trefethen on Chebfun research activities,
    Austin on our Git procedures, Hrothgar on our web site, Trefethen on
    Chebfun software engineering, Austin on our class diagram, Birkisson
    on Chebfun's ODE structures,....

  - **Exploring Chebfun as users** _(Wednesdays 3:00-4:30 for 8 weeks)_

    Hands-on play-with-Chebfun sessions on a different topic each week.
    The focus will be on *use* of Chebfun (with reference to the relevant
    sections of the Guide) and generation of new Examples, not on development
    of new code.  Each session will consist of 60 minutes of exploration
    followed by 30 minutes of discussing some things we've learned and
    showing off some things we've done.  Possible topics may include
    ODE IVPs, periodic problems, rectangular vs ultra discretizations,
    splitting, quasimatrices, delta functions, unbounded domains, Chebfun2,
    kind1 vs kind2,....


3. **V5 STATUS AND OPERATIONS**

  1. _V5 PERFORMANCE_ (Hrothgar).

    Trefethen has asked Jon Cherrie of MathWorks about a possible visit
    Nov. 6 or 27 to help us investigate Chebfun v5 performance concerns.

    Hrothgar presented v5 timing experiments, which can be found on
    GitHub as chebfun/chebfun issue #1130.  Here are the 11 cases he found
    of slowdowns worse than 3:
  ```
                   Chebfun       v4       v5     slowdown
                   command      time     time    factor
      -----------------------|--------|--------|----------
                 chebfun(f)  |  0.28  |  2.02  |  7.18
               find(f==0.6)  |  2.91  |  9.26  |  3.19
                     fix(f)  |  5.18  | 18.29  |  3.53
                   floor(f)  |  5.21  | 15.64  |  3.00
               horzcat(f,g)  |  0.10  |  1.16  | 11.56
               isequal(f,f)  |  0.06  |  0.84  | 13.09
                  plus(f,g)  |  0.23  |  0.79  |  3.50
            repmat(f, 1, 6)  |  0.62  |  2.49  |  4.01
                    sign(f)  |  1.59  |  4.83  |  3.04
                simplify(f)  |  0.07  |  0.24  |  3.44
                   uplus(f)  |  0.03  |  0.14  |  5.07
  ```

  2. _ALLOWING OPERATIONS BETWEEN FOURFUNS AND CHEBFUNS_ (Montanelli).

    A longstanding question is whether operations between fourfuns and
    chebfuns should be permitted, with chebfuns as the results.
    Montanelli has produced a document `chebtech_fourtech_montanelli.pdf`
    advocating this change, which in particular would allow greater
    flexibility in creating chebops for periodic problems.  After 
    discussion it was agreed to make the change.  Thus for example,
    if `f` is a fourfun and `g` is a chebfun, then `h = f+g` will work, and
    `h` will be a chebfun.  Montanelli will take the lead in making it happen.

  3. _TRIG VS FOUR NAMING_ (Trefethen, Javed, Montanelli, Wright).

    The discussion has gone on about using TRIG as our standard prefix for
    everything periodic that users see, such as TRIGCOEFFS, TRIGINTERP,
    TRIGBARY, TRIGSTRIPPLOT, `'trig'` as an alternative option to `'periodic'`
    calling sequences, TRIGREMEZ, "trigfun" as an informal term rather than
    "fourfun", "TRIGATAP" as an informal name for the periodic analogue
    of ATAP, etc.  See
    [chebfun/chebfun issue #1102](https://github.com/chebfun/chebfun/issues/1102).
    Javed has produced
    a document recommending TRIG, available as `trig_vs_four_javed.pdf` in
    the dropbox.  Wright has produced a document discussing various options
    but not objecting to TRIG, available as `trig_vs_four_wright.pdf` in the
    dropbox.  Trefethen feels strongly about keeping things easy for users
    to remember and accordingly votes for TRIG.  Montanelli sees arguments on
    both sides.  (We all agree that "Fourier spectral methods" is the
    standard term, not "trigonometric spectral methods".  Wright raises
    the question of whether we should keep FOURCOEFFS in addition to 
    the name TRIGCOEFFS.)

    We discussed these matters and agreed to change FOUR to TRIG *everywhere*,
    including class names such as FOURCOLLOC and FOURTECH.  Javed will
    take the lead in making it happen.

    An issue that will arise is when a users sets up a "periodic" differential
    operator whose coefficients fail to be periodic, as will now be possible.
    Instead of going up to a grid of size 4096, can we find a faster and
    more elegant way to warn the user that they've probably made a mistake?
    Driscoll suggested applying the operator to a periodic function and
    checking whether the result is periodic.

    We also agreed to allow both 'periodic' and 'trig' flags in calling
    sequences, with no deprecation for the moment.

    There was discussion of whether TRIGFUN should be introduced as an
    alias for CHEBFUN(...,'trig').  Users would like this and it's easy
    to do.  On the other hand it might tie our hands as regards future
    more substantive uses of the word TRIGFUN.  The agreement was that
    if anyone wants to pursue this, they should write a position paper
    for discussion, with Grady Wright included in the discussion.

  4. _REVERSING ORDER OF COEFFICIENTS_ (Javed).

    Javed reported that he is making
    progress in reversing the order of Chebyshev coefficients from
    Matlab's backwards order to the mor sensible one.  We've already
    done this at user level for CHEBCOEFFS; Javed is in the process of
    doing it at the lower levels too.


4. **RESEARCH TOPICS**

  Javed presented a paper on Chebfun filter design, which is working
  beautifully with don't-care regions following the Parks-McClellan/Remez
  technology used by engineers.  It was agreed that he will reconsider
  his API, starting from Matlab's existing FIRPM command and API.
  Our starting point should be to offer users FIRPM capabilities in
  a Chebfun context.  What part of this model makes sense and in
  what ways should we deviate from FIRPM?

  Aurentz outlined a project he did with a physics undergraduate
  at Boise State this summer on computation of Schrödinger eigenstates
  in Chebfun.  This worked very well on bounded domains, not so well
  on unbounded domains.  At the next meeting he may tell us more.


5. **NEXT MEETING**

  Thursday, Oct 2, 3:15–4:30