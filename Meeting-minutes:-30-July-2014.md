_Attendees: Anthony Austin, Asgeir Birkisson (Reykjavik), Toby Driscoll (Delaware),
Nick Hale (Stellenbosch), Hrothgar, Mohsin Javed, Nick Trefethen, Kuan Xu._


1. **EXAMPLES**

    Symbolic and numerical integration (Trefethen) [quad/SymbolicNumeric.html]

    Nullspace of a linear operator (Hale and Guettel)
    [an oldie recently reinstalled in v5] 
    Hale mentions that he knows no other tool in existence for such computations.
    This may be relevant to Hrothgar's research.


2. **CHEBFUN TEAM**

    Kuan Xu visited Loughborough last week and unexpectedly found himself
    spending five hours showing Chebfun to the Mathematical Modelling group.
    Their particular interests are in time-dependent PDEs, such as
    Kuramoto-Sivashinsky.  They would love for PDE15S to work for periodic
    functions.  

    Trefethen is visiting Korea next week and giving two Chebfun talks.
    - http://mathsci.kaist.ac.kr/en/schedule/seminar.php
    - http://voronoi.hanyang.ac.kr/icms2014/

    Interview with Trefethen now up at Ned Gulley blog: see
    - http://blogs.mathworks.com/community/2014/07/29/a-chat-with-chebfuns-nick-trefethen/

    Hrothgar has sent out a tweet on this.


3. **V5 STATUS AND OPERATIONS**

    Birkisson's backslash for IVPs: the latest news is that now this has
    been incorporated into Chebgui.  The aim is to have this in the
    development branch by late August.  Then an ODE book can get underway.
    Austin raised the question of other potential uses of "treevar".

    Hrothgar will respond to Pagercic's help inquiry on the subject of
    pathdef.  This may possibly entail writing a new FAQ entry.

    Trefethen will respond to Bhattacharjea on the subject of three
    related issues:
      - are there plans to set up a new discussion list?
      - is there a public roadmap with proposed features, fixes, etc.?
      - is there a public developer's mailing list?
    The answers to his questions at present are no.  However, we know
    these things are important and we have established a committee to
    map out a plan: Trefethen, Birkisson, Hrothgar, Xu.  Birkisson and
    Javed emphasized that although we have no developer docs as yet per
    se, there's a great deal of carefully put together information in our
    classdefs.

    Austin will look at Hale's FOV pull request.

    Proposal for a "cheb" or "chebtool" or "chebutils" package (Driscoll):
    The proposal below was discussed and met with favor, though Austin
    raised the questions of how recent a MATLAB version users would need
    to use packages, and also of performance hits.  Driscoll will go
    ahead, including establishing in a "readme" a set of conditions we
    discussed.  We will proceed slowly in the upcoming weeks and see how
    the idea of "import cheb" functionality sits with us.

    The Proposal:

    > We have a number of functions that supply "tools" or "utilities".  These
    > include items like ode113 and interp1 (currently static chebfun methods), the
    > proposed dct functions, and several things buried in examples and tests (!)
    > such as Bernoulli polynomials and B-splines.  These functions are all leaves
    > of the dependency tree; i.e., no chebfun methods depend on their existence.
    > 
    > We have already decided that we don't like putting most of these functions
    > in the root chebfun directory; they do not stand out that way.  For the time
    > being we are parking them in chebfun as static methods.  Not only does this
    > conflate the core purpose of the chebfun class with this different
    > capability, but it discourages more innovation, as changes to the chebfun
    > class definition seem momentous.
    > 
    > A directory in the root called "+cheb" is considered a Matlab package.
    > Functions parked there will be available as, for instance, cheb.ode113
    > if the root of chebfun is already on the path.  Or, they can be called
    > without prefix if "import cheb.*" is issued first.  (The actual name to
    > be used is clearly part of the debate.) 


4. **RESEARCH TOPIC**

    Trefethen: a review of Google Scholar hits on "Chebfun" in 2014.  See file
    GoogleScholar2014.pdf in the dropbox.  Since 2007, our numbers of hits per
    year have been growning exponentially with a doubling time of 2 years.
    2007:3, 2008:11, 2009:24, 2010:34, 2011:42, 2012:60, 2013:85, 2014:54 to July.
    Functions, quadrature, and ODEs are all poplar.  Chebfun2 is not yet showing
    up in publications.  Quasimatrix linear algebra does not appear.


5. **NEXT MEETING**

    August 13, 1515-1630 BST.
