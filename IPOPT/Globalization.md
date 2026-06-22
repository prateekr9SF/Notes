In primal-dual interior point methods such as IPOPT, globalization strategies are employed to ensure robust convergence from arbitrary initial iterates, particularly when the local Newton step is not a descent direction or when the iterates are far from feasibility. Rather than relying solely on pure Newton updates, IPOPT incorporates globalization mechanisms that balance progress toward optimality and feasibility while maintaining stability of the iterates. 

The primary globalization technique used in IPOPT is the filter line-search method, complemented by step-size safeguards and restoration procedures. 

## Filter line-search method

The filter method replaces the traditional merit function approach by maintaining a set (the filter) of pairs ($\theta$, $f$), where $$\theta(x) = || g(x) - s || $$

measures the constraint violation and $f(x)$ is the objective function. A trial step $x_{k+1} = x_k + \alpha \delta x$ is accepted if it provides sufficient improvement in either feasibility or optimality, i.e, it is not dominated by any entry in the filter: $$\theta(x_{k+1}) < (1- \gamma_{\theta})\theta(x_k)$$
where $\gamma_{\theta} \in (0,1)$ is a small constant. This approach avoids the need to combine objective and constraint violation into a single scalar function, thereby improving robustness for highly nonlinear problems where such trade-offs are difficult to tune. 

To ensure stability of the interior point iterates, IPOPT also enforces fraction-to-the-boundary rules on the step size $\alpha$, which guarantee that slack variables and dual variables and dual variables remain strictly positive: $$s_{k+1} = s_k + \alpha \Delta s > 0$$
This is typically enforced by restricting the step length as $$\alpha  \leq \tau min \bigg( \frac{s_i}{\Delta s_i}: \Delta s_i < 0 \bigg)$$
where $\tau \in (0,1)$, ensuring that iterates remain in the interior of the feasible region. 

In cases where the file line-search fails to produce an acceptable step-typically due to poor linearization of highly nonlinear constraint behavior- IPOPT invokes a restoration phase, which attempts to recover feasibility by solving a modified subproblem that emphasizes constraint satisfaction. This phase often involves minimizing a feasibility measure such as $$ \min{x} ||g(x)||$$
(possibly with regularization), while temporarily relaxing the objective. Once sufficient feasibility is restored, the algorithm returns to the main optimization phase. 

## KKT-error method

IPOPT supports KKT-error-based globalization, which uses a direct measure of optimality based on the residuals of the perturbed KKT conditions. Instead of separately tracking objective reduction and constraint violation, this approach monitors the overall nonlinear system error associated with the primal-dual formulation. Specifically, theKKT residual can be written as $$[
R(x, s, \lambda, z) =
\begin{bmatrix}
\nabla f(x) + \nabla g(x)^T \lambda - z \\
g(x) - s \\
S Z e - \mu e
\end{bmatrix}
$$


where $S=diag(s),Z=diag(z)$, and $e$ is the vector of ones. The KKT error is then defined as a norm of the residual, typically $$ ||R|| = || \nabla f(x) + \nabla g(x)^T \lambda - z|| + ||g(x) - s|| + || SZe - \mu e||$$
In KKT-error-based globalization, a trial step $(x_{k+1}, s_{k+1}, \lambda_{k+1}, z_{k+1})$ is accepted if it produces sufficient reduction in this residual norm: $$ ||R_{k+1}|| \leq (1- \eta) ||R_k||$$
for some $\eta \in(0,1)$. This ensures that each accepted iterate makes meaningful progress toward satisfying the full set of optimality conditions, rather than prioritizing feasibility or optimality in isolation.  For more details, read [[Free mode]]


This approach is particularly useful in conjunction with adaptive barrier parameter strategies, where the reduction of $\mu$ is tied to the progress in the KKT residual. For example, IPOPT may allow more aggressive decreases in $\mu$ when the KKT error is rapidly decreasing, and enforce more conservative updates when progress stagnates. Compared to filter methods, KKT-error-based globalization provides a more unified and theoretically consistent measure of convergence, especially near the solution where the KKT system accurately characterizes optimality. 

However, because the KKT residual aggregates multiple components with potentially different scales, careful scaling and weighing are important in practice to avoid domination by a single term (e.g complementarity vs. feasibility). For this reason, KKT-based globalization is often used in combination with other safeguards, such as fraction-to-the boundary rules and restoration phase. 

