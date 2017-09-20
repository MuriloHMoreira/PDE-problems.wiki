Small intro into Heat Transfer...
* Energy balance to deduce the pde
* Common BCs:
  * Dirichlet BC
  * Neumann BC
  * Robin BC
  * Radiation BC (?)
* Analytical solution (Fourier Series)
* Numerical solution via finite elements -> Variational form


***

The notebooks regarding the Heat Transfer problems will introdue some interesting aspects of FEM with FEniCS. They are:

* Use of explicit method for time derivatives (forward finite differences approximation)
* Three different ways of posing and solving the variational form:
  * Simple approach using `solve()` function
  * Assembeling the system of algebric equations to be solved
  * Construction of a solver object
* Nonlinear problems
* Methods to assess the residual and number of iterations on newton method
* How to plot data in 1D

