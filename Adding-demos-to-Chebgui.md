This document describes how demo can be added to the collection in Chebgui.

Every ```chebgui``` demo is stored in a ```.guifile```, which can be found in the ```chebguiDemos``` folder in the Chebfun trunk folder. They are sorted into folders corresponding to boundary-value problems, eigenvalue problems, initial value problems, and partial differential equations.

Each ```.guifile``` is a complete description of the problem it specifies. A ```.guifile``` includes:

* The name of the demo.
* Whether the problem specifies a scalar problem or a coupled system.
* The space domain of the problem.
* In the case of PDEs, the time-domain also needs to be specified.
* The differential equation of the problem.
* The boundary conditions of the problem.
* Initial guess for the Newton iteration for nonlinear BVPs (optional), or the initial condition for a PDE.
* In addition, it is possible to specify options for when solving the problem, for example, whether damping should be turned on or off for a Newton iteration, or the length of the pause which determines how long each plot is shown.

The simplest way to see how a problem is to be specified is to look at some of the currently existing demos. Here is the ```.guifile``` for the demo _Coupled system with sin(v) and cos(u)_:

```
'Coupled system with sin(v) and cos(u)'
'system'
domain = '[-1 1]';
DE = {'u" - sin(v) = 0';'cos(u) + v" = 0'};
BC = {'u(-1)  = 1';'v''(-1) = 0';'u''(1)  = 0';'v(1)   = 0'};
init =  {'u =  (x-1)^2 - 3';'v = -(x+1)^2 + 4'};; tol = '1e-10';
damping = '0'; plotting = '0.4';
type = 'bvp';
```

For installing a new problem, save it on the appropriate subfolder of the ```chebguiDemos``` folder. Next time you start up ```chebgui```, it should load automatically in the list of demos. If the demo loads successfully when selected and runs as expected, you've (probably) been successful in installing it! 

Commit it to GitHub for review, and it'll soon find its way into the development branch of Chebfun.