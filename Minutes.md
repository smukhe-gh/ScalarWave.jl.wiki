# Meeting Minutes

### 18th October 2018
* Compute scattering amplitude for the Schwarzschild case
* Check coefficient fall-off and automatic convergence. 
* Solving the scalar wave equation with a dynamical field--what changes? 

### 3rd August 2018
* Test summation-by-parts for a spectral discretization. This is cool.
* One cannot impose derivatives on the null boundaries.
* Choose different weights to see if you can get the WB operator to be diagonal. Can this work for an action 
principle? 

### 26th July 2018
* We were solving the wave operator instead of the action operator. What additional terms do we need to fix this?
* Visualize the Green's function for the operator--domain of dependence?
* Finite element approach to Einstein's equations in terms of differential forms.
* Use Lagrange multipliers to impose boundary conditions at the level of the action. 
 
### 3rd July 2018
* Move to non-compactified Schwarzschild background. 
* To fix issues, use distorted coordinates for Minkowski spacetime. 
* Try a simpler problem for compactification; for example the Poisson equation in 1D. 
* Compute on Vaidya spacetime--testbed for HR? 
* Constructing the operator is computationally intensive--find ways to speed it up.

### 8th May 2018
* Impose symmetry on the field, not on the background, by setting the derivatives in theta and phi to zero. However, is this a consistent choice?
* Check out Kaluza-Klien reduction.
* Check how the grid distorts upon compactification. 
* Check if you're able to represent the metric accurately.
* Compute the expansion, Hawking mass, and the action as diagnostics. 
* Test if the action is indeed minimum for the metric by perturbing along a parameter.
* Check at every point if the metric satisfies the field equations. 

### 1st May 2018
* Conformal compactification in 1+1 is boring. As the next step, go to 3+1 in spherical symmetry, which is effectively still 1+1. 
* Fix issues with convergence for a larger number of elements. This is crucial for going to 3+1.
* Structure-of-Arrays vs. Arrays-of-Structures. Have routines that implement both. The former is efficient for global operations, while the latter is more suitable for pointwise computation.  
* Have operations defined for tensorial quantities.
* Make convergence tests for potential.

### 24th April 2018
* Talk to Eric or Badri about the energy computation on the null hypersurface.
* Find coordinates that are well suited for large r. The current {u,v} coordinates don't span well for large r's.
* Compute scattering with a space-time potential "PI".

### 18th April 2018
* Visualize the coordinate transformations and the spacetime. You should have a feel for what values of the Kruskal coordinates correspond to the standard Schwarzschild coordinates. You can also compute the expansions. 
* Allow for logarithmic or even arbitrary grid spacing, since this should be dictated by the spacetime and the field you're putting on it.
* The coordinate transformations should be robust--use a bracket to find the root.
* For the conformal invariance, add the terms in the action which leaves the *form* of the action invariant.
* First, implement the compactified spacetime in Minkowski and then Schwarzschild.

### 10th April 2018
* Solve the scalar wave equation in a curved background in Kruskal coordinates. 
* Figure out the changes required to solve the wave equation in the compactified domain.
* Compute the energy fluxes around the boundaries. Figure out how to integrate a vector field on a curved manifold. 
* How do we check for well-posedness in a null formulation?
* Test summation-by-parts. This is quite important as it checks for well-posedness. One can also test the bounds on error to check if we are solving a well-posed initial value problem.
* Use MPI with futures? 
* Assign futures randomly to processes. This could help with evenly distributing the load. One could also create a work queue and assign work to processes (see work stealing?) but this is more involved.
* In 2+1 dimensions, with r, \theta coordinates, one needs to be careful while computing derivatives near the origin. Find analytical expressions that respect the symmetries (think A_{\mu}) and have consistency checks in place (Eigenfunctions of the Laplace operator?). 

### 16th March 2018
* h-convergence is now under control. Solve a vector wave equation on a curved background using spatial compactification.

### 13th March 2018
* h-convergence has problems for np = 243 even for exact polynomials. Fix this. 
* Can we use our infrastructure for initial data solver? Start with an initial guess; impose boundary conditions patchwise, and solve a sparse linear system using iterative solvers.

### 6th March 2018
* Document the numerical methods.
* Test h-convergence with a PDE. Choose 2 points in each patch, since then the error is rather large. 
* Projected functions can be discontinuous at the boundaries. Convince yourself about this. 

### 27th February 2018
* To project functions on the patch/boundary, compute at 2N modes, and then keep only N modes (to prevent aliasing).
* Profile the functions--identify hotspots.
* Investigate why QuadGK is so slow.

### 21st February 2018
* Sketch a plan for layering up the code. Patches should know as little as possible about their environment.
* Re-define the functions such that a patch only knows of coordinates.
* Re-write functions to represent a function on a patch/multiple patches.

### 20th February 2018
* Define structs for local and global coordinates, and if necessary, define their algebras (vector spaces).
* Make the code dimension independent. Could help catch errors.
* Have 1D functions for coordinate transformation.
* Debug coordinate transformations [see code for comments].
* Test edge cases for coordinate transformations.
* Use Cartesian Indices.
* To check Gaussian integration accuracy, set the upper limit on the threshold of allowed error using eps.

### 9th February 2018
* Write plotting scripts for Julia.
* H-convergence doesn't look good. Check where the error is on the grid. The error should go down as 1/2^n. 
* Have test cases for the restriction and prolongation routines. Test R.P = I and (P.R)^2 = P.R
* Test Gaussian Integration.
* Test the convergence routines with exact functions (polynomials).
* Project the boundary conditions onto the grid (current errors could be due to aliasing).

### 1st February 2018
* Use enums for basis type or boundary types. 
* Convert patch interpolation operations to element-wise operations.

### 30th January 2018
* Have methods to go from a single patch to multiple patches. Note that you have different dimensional vector spaces. These are the restriction and prolongation routines.
* Figure out the actual work done by the algorithm and the cost of memory access. Accessing memory is ~100 times more expensive than a floating point operation.
* Dump data using standard libraries for visualization. For eg.; use HDF5.
* Have the ability to go from p to p+1 modes by padding the coefficient matrix.
 
### 20th January 2018
* Use rational numbers for a test case.
* Compute the coefficients direction wise. This is much cheaper than doing the entire matrix solve.
* Pass in a tuple of boundary conditions.

### 16th January 2018
* Express the operator and boundary conditions as D+B, instead of replacing rows.
* Check the commutativity of the derivative operator.
* Have a test case to check summation by parts property.
* Have a function that takes in the boundaries and gives a patch.
* Have custom types representing patches and boundaries.
* Implement Futures. Futures should always be initialized for the most expensive parts of the computation.
* Test h and p convergence.