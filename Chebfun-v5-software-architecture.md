_[A PDF version of this document is available here.](https://www.dropbox.com/s/ezeso2d7gv15n2u/v5architecture.pdf?dl=0)_

----

_Written by Anthony P. Austin, October 2014._

This document describes the software architecture of Chebfun v5 and explains
how the various classes which comprise the system relate to one another.  It
does not go into detail regarding specific algorithms but rather gives a
higher-level view of how the system is put together.  It is hoped that this
document will be useful as a road-map for present and future developers of
Chebfun as well as anyone wishing to delve deeper into the software to
understand how some part of it works.

Global Architecture
-------------------

Globally speaking, Chebfun v5 breaks down into two major subsystems:

 * FUNCTION APPROXIMATION — This subsystem consists of classes used for
   constructing and working with approximations of functions (i.e., chebfuns).
   On the v5 class diagram, the classes belonging to this subsystem are the
   ones colored light blue, yellow, and green, plus the orange-colored mapping
   class.

 * DIFFERENTIAL EQUATIONS — This subsystem contains all the classes used to
   implement Chebfun's ODE solvers.  On the v5 class diagram, the classes
   belonging to this subsystem are all colored red.

There are also classes implementing Chebfun2 (purple), which build directly on
top of the function approximation subsystem, a handful of utility classes
(orange) which fill various niches that are not covered by the other classes,
some classes for managing preferences (lilac), and a few classes for
implementing Chebgui (light gray).

We now examine these subsystems and their constituent classes.

Function Approximation Subsystem
--------------------------------

The function approximation subsystem is separated into essentially three
layers:

 * ONEFUN LAYER — The classes in this layer are colored green on the v5 class
   diagram, and they implement roughly the functionality of "Chebfun v1.0."
   Classes in this layer contain all of the tools needed to approximate and
   operate with global representations of (typically) smooth functions on the
   unit interval [-1, 1], including array-valued functions.  Basic algorithms,
   e.g., construction of approximations, addition and subtraction,
   differentiation, and function evaluation are all implemented here.  As an
   exception to the "ONEFUNs are smooth" rule, the technology for working with
   functions with endpoint singularities also resides in this layer.

 * FUN LAYER — The classes in this layer are colored yellow on the v5 class
   diagram.  Their main responsibility is to approximate smooth functions on
   arbitrary intervals by using a ONEFUN object together with a map from [-1, 1]
   to the interval of choice and handle the bookkeeping associated with that,
   e.g., proper application of the chain rule when differentiating so that the
   change of variables effected by the map is taken into account.  Delta
   functions are also handled in this layer.

 * CHEBFUN LAYER — An instance of the CHEBFUN class represents a
   piecewise-smooth function on an interval by approximating it by FUNs on each
   of the subintervals where it is smooth.  The main responsibility of CHEBFUN
   is to keep track of the bookkeeping associated with this.  It is also
   responsible for handling the bookkeeping required to implement the
   MATLAB-arrays-of-CHEBFUNs implementation of quasimatrices.  (In contrast to
   the array-valued-functions implementation of quasimatrices, which is handled
   by ONEFUN.) The CHEBFUN class is colored light blue on the v5 class diagram.

The relationship between these layers can be quickly summarized as follows:

       +-----------------------------------------------------------+
       | CHEBFUNs are made up of FUNs, which are remapped ONEFUNs. |
       +-----------------------------------------------------------+

Let's now look at the classes that comprise each layer.

ONEFUN Layer:

 * The ONEFUN class is an interface class which specifies which methods a
   class must possess (i.e., its interface) in order to be able to qualify as
   a ONEFUN.  For instance, all ONEFUNs must have a diff() method.  As ONEFUN
   is just an interface class, it does not contain concrete implementations for
   any of these methods.

 * A SMOOTHFUN is a ONEFUN which represents a smooth function on [-1, 1], in
   particular, one without endpoint singularities.  The SMOOTHFUN class is
   another interface class and does not implement anything of consequence.

 * CHEBTECH, CHEBTECH1, and CHEBTECH2 are SMOOTHFUN subclasses used for
   approximating smooth functions on [-1, 1] by Chebyshev interpolation
   technology.  CHEBTECH1 handles interpolants in Chebyshev points of the first
   kind, and CHEBTECH2 handles interpolants in Chebyshev points of the second
   kind.  It turns out that since we work with representations in terms of
   Chebyshev coefficients rather than values, CHEBTECH1 and CHEBTECH2 share
   many algorithms in common.  To avoid code duplication, these are factored
   out into the (abstract) CHEBTECH class.

 * TRIGTECH is another SMOOTHFUN subclass like CHEBTECH, but it is based on
   trigonometric interpolation in equispaced points instead of Chebyshev
   interpolation.  It is applicable only when approximating smooth periodic
   functions on [-1, 1].

 * The SINGFUN class represents functions on [-1, 1] which have endpoint
   singularities of the form `(1 + x)^a*(1 - x)^b`.  It works by first dividing
   these singularities out and then using a smooth approximation technology---a
   SMOOTHFUN---to represent what's left.  SINGFUN then does all the bookkeeping
   to track how the singularities interact with the various operations one
   performs and delegates the rest the of work to the SMOOTHFUN it holds.  In
   OOP design pattern terminology, we say SINGFUN is a "decorator" for
   SMOOTHFUN.

FUN layer:

 * FUN is very similar to ONEFUN in that it is another interface class which
   lays out the requirements for a class to belong to this layer.  Nothing of
   consequence is implemented here, aside from the static method detectEdge
   which contains the code for breakpoint detection.

 * A CLASSICFUN is a FUN which represents a non-generalized function on a
   arbitrary (possibly unbounded) domain [a, b].  In particular, a CLASSICFUN
   has no delta function components.  CLASSICFUN is another interface class.
   Nothing of consequence is implemented here.

 * BNDFUN and UNBNDFUN are subclasses of CLASSICFUN used to represent functions
   on arbitrary bounded and unbounded intervals, respectively.  They work by
   holding a mapping (represented by the MAPPING class) from [-1, 1] to the
   domain in question and a ONEFUN which represents function on [-1, 1] which
   results from composing with this map.  Operations involving these functions
   typically work by delegating the bulk of the work to the ONEFUN and then
   adjusting the results to account for the map.

 * DELTAFUNs are FUNs that have delta functions and thus are generalized
   functions.  They work by holding a CLASSICFUN which represents the
   non-generalized part and then maintaining some additional data structures to
   represent the location, order, and magnitude of the delta functions.
   Operations on DELTAFUNs typically work by performing the corresponding
   operations on their CLASSICFUN parts and then doing the additional
   bookkeeping required to keep track of what happens to the delta functions.
   In OOP design pattern terminology, DELTAFUNs decorate CLASSICFUNs just as
   SINGFUNs decorate SMOOTHFUNs.

CHEBFUN layer:

 * The CHEBFUN layer consists of just the CHEBFUN class, the function of which
   was described above.

The layered structure is directly reflected in the sequence of operations that
occurs whenever one performs operations involving CHEBFUN objects.  As an
example, suppose we have constructed a CHEBFUN

    f = chebfun(@(x) sin(x), [0 1]);

This CHEBFUN consists of a single FUN—a BNDFUN, since it has no delta
functions and the domain [0, 1] is a bounded interval—which has as its ONEFUN
a SMOOTHFUN, since f has no endpoint singularities.  By default, Chebfun will
use a CHEBTECH2 as the particular SMOOTHFUN of choice unless this choice is
overridden.  If we then, for instance, differentiate f by calling diff(f), the
following sequence of operations takes place:

 1. We begin in the diff() method of CHEBFUN, which simply calls diff() on its
    lone FUN.

 2. That FUN is a BNDFUN, so we end up in the BNDFUN diff() method, which then
    calls diff() on its ONEFUN.

 3. The ONEFUN which the BNDFUN wraps is a CHEBTECH2, so we end up in the
    diff() method of CHEBTECH2, which computes the derivative using a
    recurrence relation for the Chebyshev coefficients.  This method then
    returns a new CHEBTECH2 which represents the derivative.

 4. After CHEBTECH2 diff() returns, we wind up in BNDFUN diff(), which stores
    the newly created CHEBTECH2 after multiplying it by a constant to account
    for the chain rule.

 5. BNDFUN diff() returns, and control passes back to CHEBFUN diff(), which
    stores the differentiated BNDFUN.

This example is simple, but it is prototypical.  Virtually every operation on a
CHEBFUN works by first proceeding all the way down into the ONEFUN layer, where
most of the work is handled.  Once this is done, the resulting object is passed
back upward through the layers, where corrections are then made to take into
account things like domain maps, endpoint singularities, and delta functions.

Differential Equations Subsystem
--------------------------------

Other Classes
-------------

Chebfun also contains several classes which do not belong to either of the two
major subsystems:

 * CHEBFUN2 CLASSES — The CHEBFUN2 class implements Alex Townsend's scheme for
   approximating bivariate functions on rectangles using low-rank approximation
   technology.  It builds directly on top of CHEBFUN:  a CHEBFUN2 represents a
   bivariate function of x and y as a sum of terms of the form
   `d_j*c_j(y)*r_j(x)`, where `d_j` is a scalar, and `c_j` and `r_j` are
   CHEBFUNs.  The CHEBFUN2V class uses multiple CHEBFUN2 objects to represent
   vector-valued functions of two variables.

 * CLASSES FOR MANAGING PREFERENCES — The CHEBFUNPREF and CHEBOPPREF classes
   manage preferences for the function approximation and differential equations
   subsystems, respectively.  Code that is common to CHEBFUNPREF and CHEBOPPREF
   is factored out into the abstract class CHEBPREF, which also houses a few
   utility functions which are useful for working with preferences.

 * UTILITY CLASSES — There are three classes in this category, all of which
   are unrelated to one another:

    - The DOMAIN class can be thought of representing row vectors of real
      numbers whose entries are constrained to be ordered, i.e., row vectors
      suitable for use as domains of CHEBFUNs.  Aside from one or two utility
      functions which perform domain-related tasks, this class exists mainly to
      provide backwards compatibility with Chebfun v4, in which it played a
      slightly more prominent role.

    - An object of the MAPPING class represents a smooth bijective map from
      [-1, 1] onto another interval.  It works by simply storing MATLAB
      function handles for such a map, its inverse, and its derivative.  The
      MAPPING class also has static methods for creating commonly used maps.

    - The CHEBDOUBLE class is an auxiliary class used by PDE15S.  It was
      introduced as a remedy for some of the syntax problems that troubled that
      function in Chebfun v4.  A CHEBDOUBLE object is essentially a vector of
      doubles which are assumed to come from a Chebyshev grid, and the standard
      functions which act on vectors of doubles are overridden to take this
      into account.

 * CHEBGUI CLASSES — The CHEBGUI and CHEBGUICONTROLLER classes manage the
   state of a running instance of the Chebgui application.  The CHEBGUI class
   itself handles the loading of demos and, with the aid of the STRINGPARSER
   class, translates input inserted into the UI fields into a problem
   specification that can be passed to CHEBOP.  The CHEBGUICONTROLLER class
   controls the look and feel of the UI layout.  The CHEBGUIEXPORTERBVP,
   CHEBGUIEXPORTEREIG, and CHEBGUIEXPORTERPDE classes handle the exporting to
   an M-file of a problem entered into Chebgui interface.  Code common to these
   exporter classes is factored out into the CHEBGUIEXPORTER abstract base
   class from which all of them inherit.