In geometrically nonlinear FEA, the governing problem is the equilibrium of internal and external forces expressed in residual form as $$ R(u) = F_{ext} - F_{int}(u) = 0$$
where $\mathbf{u}$ is the global displacement vector, $F_{ext}$ is the applied (external) force vector, and $\mathbf{F_{int}}(u)$} is the internal force vector arising from stresses within the structure. The problem is nonlinear because the internal forces depend on the displacement through both the strain-displacement relationship and the constitutive response.  

In a geometrically nonlinear setting, the strain itself is a nonlinear function of displacement, and the stiffness depends on the current deformed configuration. 

The internal force vector is computing from the stress field over the domain and can be written in the discretion form as $$F_{int} = \int_{\Omega} B^T(u) \sigma(u) d \Omega $$
where $\mathbf{B(u)}$ is the strain-displacement matrix (which may depend on the current configuration in large displacement problems) and $\mathbf{\sigma(u)}$ is the stress tensor. Because both $\mathbf{B}$ and $\mathbf{\sigma}$ depend on $\mathbf{u}$, the internal force is nonlinear in $\mathbf{u}$ , making the equilibrium nonlinear. 

To solve this nonlinear system, the Newton-Raphson method is used. The idea is to iteratively linearize the residual equation and around a current estimate $u^{(k)}$. A first-order Taylor expansion gives $$ \mathbf{R (u^{k} + \Delta u) \approx R(u^k) + K_T^{(k)}\Delta u}$$
where $\mathbf{K}_T^{(k)} = \frac{\partial F_{int}}{\partial u}|_{u^{(k)}}$
 is the tangent stiffness matrix evaluated at the current iterate. Enforcing equillibrium at the next iteration $(\mathbf{R} = 0)$ leads to the linear system $$ \mathbf{K}_{T}^{(k)} \Delta u^{(k)} = \mathbf{R} (u^{(k)}).$$
 This equation is solved for the displacement correction $\Delta (u)^{(k)}, and the solution is updated as: $$ u^{(k+1)} = u^k + \Delta u^{k}$$
 The [[tangent stiffness matrix]] $K_T$ plays a central role in the method. It represents the derivative of the internal force with respect to displacement and includes contributions from both the material behavior and geometric effects.

In geometrically nonlinear problems, it typically consists of a material stiffness component and a geometric stiffness component, the latter arising from stress stiffening effects. Accurate construction of this matrix is essential for achieving the quadratic convergence that Newton-Raphson is known for. 

Because the nonlinear problem may not converge if the full load is applied at once, the solution is typically carried out incrementally using a load parameter $\lambda$. The equilibrium equation is rewritten as $$ R(\mathbf{u}, \lambda) = \lambda \mathbf{F}_{ext} - \mathbf{F}_{int}(\mathbf{u}) = 0 $$
where $\lambda$ varies from 0 to 1. The analysis proceeds in increments, increasing $\lambda$ by a step $\Delta \lambda$. At each increment $n$, the load level is updated as $$\lambda^{(n)} = \Delta \lambda + \lambda^{(n-1)}$$, and the Newton-Raphson iterations are performed to find the corresponding displacement field. 

Within each load increment, the iterative procedure consists of computing the internal forces, forming the residual, assembling the tangent stiffness matrix, solving the displacement increment, and updating the solution.  This process is repeated until convergence is achieved. Convergence is typically assessed using norms of the residual and/or displacement increment. 

One may require for convergence $$ ||R^{(k)}|| \leq \epsilon_f$$ and $$ ||\Delta u|| \leq \epsilon_u$$
or use a relative criterion such as $$ \frac{|| R^{(k)}||}{||F_{ext}||} \leq tol $$

A situation where the displacement increment becomes small while the residual remains large indicates that the iterations are stagnating: the solver is no longer making meaning progress towards equilibrium. This can occur due to poor conditioning of the tangent stiffness matrix, inaccuracies in its construction, or an excessively large load increment.  In such cases, strategies like reducing the step size, improving the tangent approximation, or introducing line search or damping may be necessary. 

## Internal force

Internal force $F_{int}$ arise from the material response to deformation - they are the structures resistance to being deformed. In FEA, they are not applied explicitly, instead, they are generated implicitly from the displacement field through strain and stress. 

The chain is $$ u \rightarrow \epsilon \rightarrow \sigma \rightarrow F_{int}$$
First, the displacement field $\mathbf{u}$ produces strains. From small-strain theory, we have $$ \epsilon = \mathbf{B} u $$For geometrically nonlinear case, this relationship is nonlinear (Green-Lagrangian strain): $$\epsilon = \epsilon(u)$$
Next, the material constitutive law gives stress: $$ \sigma = D \epsilon$$
or for non-linear materials, more generally as: $$ \sigma = \sigma(\epsilon)$$
The internal force vector is obtained by integrating stresses over the domain: $$F_{int} = \int_{\Omega} \mathbf{B}^T \sigma(u) d\Omega $$
This is the weak form of equilibrium: stress acting over the structure produce nodal forces. 

Unlike external forces, internal forces are not prescribed. They depend on how much the structure deforms: $$F_{int} = F_{int}(u)$$. This is the source of non linearity. Large deformation produces nonlinear strain. Changing geometry changes the stiffness. Stress stiffening results in additional geometric effects. 



