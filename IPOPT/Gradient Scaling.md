
Gradient-based scaling is an automatic problem-conditioning technique implemented in IPOPT to improve the numerical robustness of the interior-point algorithm when the objective function and constraints possess gradients of significantly different magnitudes.  

Large disparities in gradient magnitudes can lead to an ill-conditioned Karush-Kuhn-Tucker (KKT) system, reducing the accuracy of the Newton search direction and slowing convergence. Rather than modifying the optimization problem itself, IPOPT internally rescales the objective and constraint functions so that their gradients have comparable magnitudes during the optimization process. 

The scaled objective and constraint functions are defined as $$\tilde{f}(x) = s_f f(x)$$
and $$\tilde{g}(x) = s_i g(x)$$ where $s_f$ and $s_i$ are scaling factors for the objective and the $i-th$ constraint, respectively. Consequently, the corresponding gradients become: $$\nabla \tilde{f}(x) = s_f \nabla f(x)$$ and $$\nabla \tilde{g}(x) = s_i g(x)$$
Foe the objective function, IPOPT first computes the maximum absolute components of the objective gradient evaluated as the initial design point $$G_f = max_j |\partial f/ \partial x_j|$$
Given the use-specified parameter *nlp-scaling_max_gradient*, denoted by $G_{max}$, the objective scaling factor is computed as $$s_f = min(1, G_{max}/G_f)$$.
This, scaling is applied only when the largest objective gradient exceeds the prescribed threshold. An analogous procedure is performed independently for each constraint.

As a result, each objective and constraint is independently rescaled according to the magnitude of its gradient, producing derivatives of similar numerical scale. Although the mathematical optimum of the optimization problem remains unchanged, the rescaling modifies the conditioning of the primal-dual KKT system and consequently influences the Newton search direction, step acceptance, and barrier parameter updates computed by IPOPT. 

The optimizer therefore follows a different numerical sequence of iterates towards the central path, which may significantly affect the convergence rate, robustness, and, in non-convex optimization problems, the local optimum to which the algorithm unlimitedly converges. 





