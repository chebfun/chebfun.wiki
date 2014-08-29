_Attendees: Anthony Austin, Asgeir Birkisson, Niall Bootland, Toby Driscoll,
Hrothgar, Hadrien Montanelli, Nick Trefethen, Kuan Xu._


1. **EXAMPLES**

    [The tiger's tail](http://www.chebfun.org/examples/roots/Tiger.html) (Trefethen).  


2. **CHEBFUN TEAM**

    Bootland and Guyomard will be turning in their MSc theses Friday next week.

    Reminder that three new postdocs will arrive in Oxford October 1: Behnam
    Hashemi (Iran), Jared Aurentz (Washington State & Leuven), Mikael Slevinsky
    (Alberta & Sydney)

    Trefethen will be at NYU Sept 1–Oct 10.

    Lunch tomorrow: meet at 12:45 in the basement.


3. **V5 STATUS AND OPERATIONS**

    master/development branch dichotomy for ATAP/Guide/examples. (Hale/Austin)

    V5.0.1 release (Austin).  After some hiccups related to 
    Guide/ATAP/Examples things are now in good shape and a release is
    planned in the next day or two.  The deadline is next Monday in view
    of Trefethen's course at NYU starting on Tuesday.

    New policies for ATAP/Guide/Examples repos: we will move to 
    separate "development" and "master" branches, though still without
    code review and merging.  At present, people do everything on 
    "master"; once the change happens they will do everything on "development"
    with no other change in operations.  The point of a "master" branch
    is to tag the states of ATAP/Guides/Examples in synchrony with a
    Chebfun code release, to enable subsequent diffs.

    Proposals of the Chebfun Developers Committee were discussed; see below.
    In particular the first four numbered items were agreed.

    FOURCOLLOC API and design was discussed; again see below.


4. **RESEARCH TOPIC**

    Birkisson show show us the current state of IVP backslash, which can
    solve IVPs very flexibly to 12-digit accuracy, returning results as
    Chebfuns.  Chebgui also works in this mode.


5. **UPCOMING MEETINGS**

    During the next six weeks, while Trefethen is at NYU,
    we will have biweekly meetings on Thursdays:
    Sept 4 3:15-4:30, Sept 18 3:15-4:30, Oct 2 3:15-4:30

    Starting Oct 16, we will revert to weekly meetings Thursdays 3:30-4:45.

----

## Chebfun developers committee

_Trefethen, Xu, Hrothgar, Birkisson._

We agreed the following actions:

1. MAILING LISTS.  The project will advertise three mailing lists.
    which for clarity we will publicize as a threesome (i.e., not
    individually) wherever we discuss how to contact the Chebfun project:

      - help@chebfun.org - private, archived, as at present
      - discuss@chebfun.org - public, archived, for all kinds of queries
      - devel@chebfun.org - public, archived, for developers

    There is also, though not publicized, an announce mailing list.  In the
    v4 days, we publicized something like 7 mailing lists, including discuss,
    devel, announce, bugs, help, and admin.  Of these, admin is effectively
    folded into help and bugs into help + tracker.

2. WIKI.  We will set up a wiki on GitHub, with Hrothgar as the principal
    maintainer.  Initially at least, the wiki will grow slowly and deliberately.
    For the moment at least, the main port of call for Chebfun information will
    be the web site, not the wiki.  Among the things to be on the wiki
    are developer documents (see below) and Chebfun team minutes (see below).
    The wiki will be writeable by anybody, as is common these days.  If this
    proves a problem, we will reconsider.

3. DEVELOPER DOCUMENTS.  The wiki will include a location for
    developer documents.  Our initial policy is that nothing can be put
    here without Trefethen's approval.  The reason for this is that he
    feels strongly that developer documents must be things that have
    had wide discussion and buy-in.  Initially, two documents have been
    approved: the v5 class diagram, and the v5 style conventions.

4. CHEBFUN TEAM MINUTES.  The Wiki will contain a collection of Chebfun
    team minutes.  These will be "public versions" of our weekly minutes,
    with Trefethen in charge, at least initially, of separating public
    from private.  Initial experience suggests that very little will need
    to be removed for the public versions.

### Questions

Here are some questions we've been discussing, with a few comments:

1. How, and how much, should the Chebfun project plan ahead?

    [Nothing new to report.]

2. Should there be a list of tasks that outside developers might tackle?

    [We'd all like this for cut-and-dried stuff like "let's speed up program
    XXX!", but we're not ready to proceed since there is uncertainty about
    how to handle larger topics with research and design implications.]

3. Should there be a public list of milestones for future releases?

    [Yes and no.  On the one hand, we agree that such information should be public
    when it exists.  On the other hand, there is some question about its
    existence since it's not clear how much future releases are going to be
    planned.  The v5 release was unusual in being driven by a hard deadline.]

4. What's the right configuration of a "core team"?  Who should have voting power?

    [We agree that no decisions are needed on this at present.]

5. Should we aim to separate "core" from "non-core" parts of Chebfun?

    [We agree that although this may be great one day, for the moment it's not
    practical.  Fourfuns, for example, illustrate how fundamentally the Chebfun
    core is still changing.]

6. Should we have something like the OpenFOAM "unsupported user repository"?

    [Related to the item above.  The +cheb collection may be a start.]

7. Can we collect some software engineering books for the Chebfun team?

    [Yes.  Examples:

    * Chacon, _Pro Git_
    * Fogel, _Producing Open Source Software_
    * Gamma et al., _Design Patterns_
    * Loeliger (O'Reilly), _Version Control with Git_
    * McConnell, _Code Complete_

    We should agree where the books we've already got are kept!]

8. Should part of our minutes be publicly available?

    [Yes; see item 4 above.]

9. Should we rely less on the private mailing list chebfun-local?

    [Yes; the question is how.  Everyone agrees that chebfun-local should remain
    but we should aim to nudge more things toward the tracker, the wiki, and the
    devel mailing list.]

10. What's the proper role of weekly meetings? 

    [They are good.  Focus on Examples, review of outreach activities, research
    topics, and large-scale planning.]

11. Is it correct to direct all help requests to chebfun-local?

    [No, we are ready to move on.  See item #1 above.]

12. Where should we put things like the v5 class diagram?

    [On the wiki.  See item #3 above.]

13. What should our web page do to welcome new developers?

    [No discussion as yet.]

14. What developer documents should we produce, and how should we produce them?

    [See item #3 above and also the Chebfun team minutes of 2 July 2014, which
    contain a discussion of "Chebfun design documents".  Design documents may or
    may not be quite the same as developer documents.]

15. What system, if any, should we have for accumulating and approving
    developer documents?

    [See item #3 above.]

16. Should we use a wiki, whether through GitHub or otherwise?

    [Yes.  See item #2 above.]

17. What existing software project is the best model for Chebfun?

    [We looked around a bit and are impressed with FEniCS and DOLFIN as models.
    Among many advantages is the presence at Oxford of Patrick Farrell.]

----

## PROPOSED API FOR PERIODIC ODES IN CHEBFUN

_Hadrien Montanelli, Asgeir Birkisson, Nick Trefethen._

Hadrien has implemented new Chebfun features to enable solution of
linear and nonlinear periodic ODEs, both scalars and systems (not yet
EXPM and EIGS, though presumably those will come later).  Before these
features are put into the Chebfun code **and GUIDE**  [Trefethen's
emphasis!], let us discuss the API and related design matters.

#### CLASSES
We used to have @ultraS and also an abstract class <<@colloc>>
containing two classes @colloc1 and @colloc2.  Now that @fourcolloc
is in the picture, we propose that <<@colloc>> should contain both
@fourcolloc and also a new abstract class <<@chebcolloc>> containing
renamed classes @chebcolloc1 and @chebcolloc2.

#### HOW SHOULD A USER SPECIFY @CHEBCOLLOC1 VS @CHEBCOLLOC2?
It used to be that they wrote e.g. 'colloc1'/@colloc1, or 'collocation'
as an equivalent of @colloc2.  We propose that the recommended terms now
become 'chebcolloc1' or @chebcolloc1, etc., but that the old terms
remain as options, and yield warnings about deprecation.

#### AT WHAT LEVEL DO WE IMPOSE THE CONDITION OF PERIODICITY ON AN ODE?
Our current proposal is that if a chebop has the flag N.bc =
'periodic', then this should have the effect that preferences are
set such that the subsequent discretizations will be periodic,
i.e., @fourcolloc.  Users who wish to solve a periodic problem with
Chebyshev technology (in the way we've allowed for years) will have
to override this default by setting a preference appropriately.
(Alternatively the user could simply prescribe BCs like u(1)-u(-1)=0.)

#### WHAT ABOUT ULTRASPHERICAL DISCRETIZATIONS FOR PERIODIC PROBLEMS?
We don't have a periodic ultraspherical technology at the moment,
so the question is, if a user is working in ultra mode by having
set cheboppref.setDefaults('discretization',@ultraS), what should
happen when they try to solve an ODE?  Our proposal is that the
discretization should remain ultraspherical -- i.e. in this case,
the N.bc='periodic' flag will *not* invoke @fourcolloc.

#### A BIG PROBLEM!
Unfortunately, you can't make a periodic chebop with a command like
chebop(@(x,u) diff(u) + sin(x)).  The problem is that the AD part of Chebfun
first constructs a chebfun for "x" and then applies sin to it, and "x" isn't
a fourfun.  So instead, a user has to write chebob(@(x,u) diff(u) + s),
where s has been previously constructed as a fourfun for sin(x).  From
a user's point of view, this is going to be seriously confusing and
annoying.  One day maybe we will find a solution to it.  Until that day,
we are going to have to put warnings in appropriate places.

#### WHAT SHOULD CHEBGUI DO ABOUT PERIODIC PROBLEMS?
This problem, alas, affects Chebgui.  For the moment, it looks as if
Chebgui won't be able to handle periodic problems with fourcolloc.
When and if we find a solution, then Chebgui will be fine and we will
specify periodic problems to it through the usual 'periodic' flag.

#### WHEN, IF AT ALL, SHOULD CHEBFUNS BE CAST TO FOURFUNS?
Suppose we do u = L\f.  If L is periodic but f is just a chebfun,
what should happen?  Error message?  Attempt to cast f as a fourfun?
Note: if we do the latter, then at present L*u - f wouldn't work,
since L*u would be a fourfun and f would be a chebfun.  However,
maybe L*u - f *ought* to work anyway; shouldn't computations of
the form fourfun+chebfun be allowed?

#### WHERE SHOULD PERIODIC ODEs GO IN THE GUIDE?
Our proposal is that little items about periodic ODEs will be slipped
into various subsections of the ODE chapters 7 and 10.  In addition,
when and if a periodic chapter is added to the Guide, that may discuss
these matters further.
