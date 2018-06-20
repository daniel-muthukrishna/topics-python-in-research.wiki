## **DAY 6**
  **Morning** [Optimisation](https://github.com/eml11/topics-python-in-research/blob/master/optimisation.pdf)  
  Exercises  
  * Implement the steepest decent algorithm
  * Use to find Minimum of Rosenbrock Function
 
  **Afternoon** [Integration, ODEs, PDEs](https://github.com/eml11/topics-python-in-research/blob/master/ode_pde.ipynb)  
  Also
  * pdf of above [Integration, ODEs, PDEs](https://github.com/eml11/topics-python-in-research/blob/master/ode_pde.pdf)

  Exercises  
  * ODE Initial Value Problem, solve x''(t) = - k \sin x(t)
  * ODE Boundary Value Problem, solve y''(x) = y'(x) + sin(x) exp(x), y(-pi) = 0, y(pi) = 1
  * ODE Boundary Value Problem, as above but with y(-pi) = 1, y'(pi) = 0 
  * PDE Heat Equation with Source. solve Laplacian u(x, y) = exp(- 2 ((x - 0.5)^2 + (y - 0.5)^2)), u(x, 0) = 1, u(0, y) = 1 - y, u(x, 1) = u(1, y) = 0
  * PDE Heat Equation and Flow. Same Boundaries as above but with Laplacian u(x, y) = v(x, y) . grad u(x, y) + exp(- 2 ((x - 0.5)^2 + (y - 0.5)^2)), for some choice of v(x, y)
 