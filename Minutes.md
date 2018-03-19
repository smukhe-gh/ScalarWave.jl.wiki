# Meeting Minutes

### 16th March 2018
* h-convergence is now under control. Solve a vector wave equation on a curved background using spatial compactification.

### 13th March 2-18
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