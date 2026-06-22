The Interior Point OPTimizer is a large-scale nonlinear programming solver deigned to solve problems of the form $$\begin{aligned}
\min_{x} \quad & f(x) \\
\text{subject to} \quad 
& g(x) = 0, \\
& g_L \le g(x) \le g_U, \\
& x_L \le x \le x_U.
\end{aligned}$$
where $f(x)$ is a nonlinear objective function and $g(x)$ represents nonlinear constraints. IPOPT adopts a primal-dual interior point approach in which inequality constraints are transformed into equalities with the introduction of [[Slack Variables]] $s$, such that $g(x) -s = 0$ with $s . 0$, and incorporated into the objective via a logarithmic barrier function, yielding the barrier subproblem: $$ \begin{aligned}
\min_{x,s} \quad & f(x) - \mu \sum_{i} \ln(s_i)
\end{aligned}$$
where $\mu > 0$ is the barrier parameter. The method proceeds by solving a sequence of such subproblems with decreasing $\mu$ ([[Barrier parameter update]]), thereby tracing the [[Central path]] toward the solution of the original constrained problem. At each iteration, IPOPT applies Newton's method to the perturbed Karush-Kuhn-Tucker (KKT) conditions, which consist of the stationary condition: $$ \nabla f(x) + \nabla g(x)^T \lambda -z = 0$$
,the primal feasibility condition: $$ g(x) -s  = 0$$ and the complementarity condition $$s_i z_i = \mu$$
where $\lambda$ and $z$ are the Lagrange multipliers associated with the equality constraints and bounds, respectively. Linearization of these conditions leads to a sparse symmetric indefinite system involving the Hessian of the Lagrangian: $$ \nabla^2 \mathcal{L}(x,\lambda) = \nabla^2 f(x) + \sum_{i} \lambda_i \nabla^2 g_i(x)$$
and the constraint Jacobian $\nabla g(x)$, which is solved efficiently using [[Sparse linear algebra techniques]] Global convergence is ensured through a filter-line-search strategy that balances reduction in the objective function and constraint violation, rather than relying solely on a merit function.  IPOPT also allows for [[Globalization]] of the problem. 

Convergence is assessed based on measures of primal infeasibility $$||g(x|| -s ||$$, dual infeasibility $$||\nabla_x \mathcal{L}||$$, and complementarity $$s^Tz \rightarrow 0$$ as $$\mu \rightarrow 0$$
Owing to its ability to exploit sparsity, incorporate exact derivative information, and robustly handle nonlinear constraints, IPOPT is particularly well-suited for large-scale, constrained optimization problems arising in CFD, CSD and MDA/O. 

