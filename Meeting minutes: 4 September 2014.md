_Attendees: Anthony Austin, Asgeir Birkisson, Toby Driscoll (Delaware),
Hrothgar, Mohsin Javed, Hadrien Montanelli, Nick Trefethen (NYU), Kuan Xu._

In this shorter than usual meeting we went around the table
and each participant mentioned a few things on their mind.


- **ASGEIR BIRKISSON**

  Birkisson and Farrell submitted a Chebfun-related paper to SISC last week on
  the topic of deflation for computing multiple solutions of nonlinear ODE
  boundary-value problems.  This will be put up on ArXiV and made into an
  Oxford NA Group report.  Birkisson will let us know when the paper is
  available to look at.

  Birkisson's main activity in recent weeks has been work related to solving
  ODE IVPs via the backslash operator \ in Chebfun.  Progress continues and
  various bugs are being corrected.  Chebgui also works with the new IVP
  stuff.  There's a branch now on GitHub: chebfun/feature-firstOrder-reform


- **ANTHONY AUSTIN**

  Austin has reviewed outstanding pull requests and notes that there is a big
  one related to FOURCOLLOC.  Birkisson volunteered to take a look at this,
  with help from Driscoll, and maybe also input from Grady Wright.

  The question of naming for periodic functions (four/trig/fourier) remains
  unresolved.

  Austin also mentioned that the new system of having ATAP and Guide and
  Examples tagged with master branches is up and running.  It would be nice if
  we could take steps toward automating the interpretation of results from
  Nick Hale's diff scripts for ATAP/Guide/Examples.


- **KUAN XU**

  Xu's main activity recently is research related to the Faraday cage problem.

  Xu also mentioned concern that certain links remain broken, e.g. to the
  materials from the 2012 Chebfun and Beyond conference.


- **TOBY DRISCOLL**

  Driscoll has been working on revitalizing the new cheb tools directory. In
  particular, how about cheb.gallery1D and cheb.gallery2D codes to make it
  easy for users to construct 1D and 2D Chebfun examples?  This idea was met
  with enthusiasm.  Driscoll will set things in motion.

  He has also be working on 2D and 3D ideas but is not ready to present them.


- **NICK TREFETHEN**

  Trefethen is at NYU and is teaching a spectral methods course from his blue
  book, but also using Chebfun.  Half the students appear to have used Chebfun
  previously.  (Some took his ATAP course last year.)

  He raised the question of whether we should invite Jon Cherrie of MathWorks
  to pay us a visit in the fall with a view to looking at the v5 code, and in
  particular at efficiency issues.  People like this idea. November 6 or 27
  might be good dates, since the NA Group seminar at Oxford is at RAL those
  days.  Trefethen will contact Cherrie.

  Trefethen also reminded people that issue #1130 on the tracker is supposed
  to collect examples of code snippets that run at least 3 times slower in v5
  than v4.  If we had half a dozen such examples, it would help focus our
  work.  Austin thinks that "isempty"-intensive Chebfun computations should be
  a good place to look, and he will see if he can find an example.
  Ultraspherical computations also seem strangely slow, though in that case
  there's no v4 implementation to compare with.


- **MOHSIN JAVED**

  Javed had been working on a FIR filters code in Chebfun based on the Remez
  algorithm with don't-care regions, as made famous by Parks and McClellan and
  implemented in the MATLAB command FIRPM in the Signal Processing Toolbox.
  He showed a demo and agreed to produce an API document to present at the
  next group meeting.


- **HROTHGAR**

  Hrothgar reported that our discuss@chebfun.org and devel@chebfun.org lists
  have been reopened.  Austin would like to publicize this with a message to
  people who signed up in the v4 days, but first, it was agreed that our web
  site has to make it crystal clear what the three Chebfun-related mailing
  lists are.  Hrothgar will work on this and once there's consensus that the
  web site says it right, we can send a message to list members that points
  them to the web site clarification.

  Hrothgar's recent research (and transfer thesis) concern automated
  computation of adjoints for constructing Lagrangians for ODE optimality
  problems.


- **HADRIEN MONTANELLI**

  Montanelli is particularly concerned that the FOURCOLLOC pull request get
  sorted out.  His research and transfer thesis are in this area.

----

The next meeting will take place Thursday, Sept 18 3:15–4:30.
