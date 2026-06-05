Turbulent-viscosity models are based on the turbulent-viscosity hypothesis: $$<u_i, U_j>  \frac{2}{3} k \delta_{ij} - \nu_T \bigg( \frac{\partial <U_i>}{\partial x_j}  + \frac{\partial <U_j>}{\partial x_i}\bigg)$$

Given the turbulent viscosity field $\nu_t(\mathbf{x},t)$ , the above equation provides a most convenient closure to the Reynolds Equations, which then have the same form as the Navier-Stokes equations.  it is however, unfortunate, therefore, that for many flows the accuracy of the hypothesis is poor. 

If the turbulent-viscosity hypothesis is accepted as an adequate approximation, all that remains is to determine an appropriate specification of the turbulent viscosity $\nu_T(\mathbf{x},t)$. This can be written as the product of a velocity $u^*(\mathbf{x},t)$ and a length $l^*(\mathbf{x},t)$: $$\nu_T = u^*l^*$$
and the task of specifying $\nu_T$ is generally approached through specifications of $u^*$ and $l^*$. For example, in the $k-\epsilon$ model, $u^*$ and $l^*$ are related to $k$ and $\epsilon$, for which modeled transport equations are solved. 

[[Two-Equation Turbulence Models]]




