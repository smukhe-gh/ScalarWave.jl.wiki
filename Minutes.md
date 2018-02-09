# Meeting Minutes

### 1st February 2018
* Use enums for basis type or boundary types
* Convert patch interpolation operations to element-wise operations.

### 30th January 2018
* Have methods to go from a single patch to multiple patches. Note that you have different dimensional vector spaces. These are the restriction and prolongation routines.
* Figure out the actual work done by the algorithm and the cost of memory access. Accessing memory is ~100 times more expensive than a floating point operation.
* Dump data using standard libraries for visualization. For eg.; use HDF5. 
* Have the ability to go from p to p+1 modes by padding the coefficient matrix.
 
### 20th January 2018
* Use rational numbers for a test case [TD]
* Compute the coefficients direction wise. This is much cheaper than doing the entire matrix solve. [D]
* Pass in a tuple of boundary conditions in the future. [F]

### 16th January 2018
* Check the commutativity of the derivative operator. [D]
* Have a test case to check summation by parts property. [TD]
* Have a function that takes in the boundaries and gives a patch. [D]
* Have custom types representing patches and boundaries. [D]
* Implement. Futures should always be initialized for the most expensive parts of the computation. [TD]
* Test h and p convergence. [D]