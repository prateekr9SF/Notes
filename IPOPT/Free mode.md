In IPOPT's adaptive barrier algorithm, KKT-error-based globalization operates through two distinct phases known as *free mode* and *monotone mode*. 

During free mode, the barrier parameter $\mu$ is updated adaptively according to a barrier parameter oracle, such as the LOQO, Probing or Quality Function Strategy, with the primary objective of reducing the overall Karush-Kuhn-Tucker (KKT) error rather than enforcing a strict decrease in either the barrier parameter or the barrier objective function. 

Let $\Phi_k$ denote a measure of KKT residual at iteration $k$, which may be expressed generically as:

$$
\Phi_k
=
\left\|
\begin{bmatrix}
\nabla_x L(x_k,\lambda_k,z_k) \\
c(x_k) \\
X_k Z_k e - \mu_k e
\end{bmatrix}
\right\|_2 ,
$$


where $L(x, \lambda, z)$ is the Lagrangian, $c(x)$ denotes the constraint residuals, and $X_kZ_ke - \mu_k e$ represents the perturbed complementarity conditions. Rather than requiring monotonic reduction of $\Phi_k$, IPOPT employs a non-monotone acceptance criterion in which a reference value is formed from the largest KKT error observed over a recent window of iterations: $$M_k = max \{\Phi_{k-l}, \Phi_{k-1+1,....,}, \Phi_k \}$$where $l$ denotes the non-monotonic window.  A trial iterate is accepted whenever $$ \tilde{\Phi}_{k+1} \leq \kappa M_k$$
where $\kappa$ is a trial reduction factor such that $0 < \kappa < 1$  and $\tilde{\Phi}_{k+1}$ is the KKT error evaluated at the trial point. 

Consequently, temporary increases in the KKT error are permitted provided the overall trend remains favorable, allowing IPOPT to take more aggressive primal-dual Newton steps and adapt the barrier parameter freely.  During this phase, the barrier paramter may either decrease of increase depending on the behavior of the KKT residuals, and the iterates are not required to closely follow the central path defined by $$x_iz_i = \mu$$
The free mode is therefore intended to rapidly reduce primal in-feasibility, dual in-feasibility, and complementarity while maintaining progress toward satisfaction of the perturbed KKT conditions. 

If the KKT error fails to decrease sufficiently over a prescribed number of iterations, IPOPT abandons free mode and transitions to *monotone mode*. In this regime, the barrier paramter is forced to decrease more systematically, the iterates are driven more closely along the central path, and stricter globalization  safeguards are imposed to guarantee convergence. This transition is triggered when the observed reduction in the KKT error fails to satisfy a criterion of the form $$\Phi_k > \eta \Phi_{k-m}$$
where $m$ denotes the monitoring interval and $0 < \eta < 1$ is a prescribed reduction factor.  Monotone mode sacrifices some of the aggressiveness of free mode in exchange for improved robustness and stronger convergence guarantees. 

In practice, however, many large-scale engineering optimization problems spend most of the optimization process in free mode because substantial reductions in the KKT residual can often be achieved without strictly following the central path. Only when the progress stalls does IPOPT revert to monotone mode, after which it gradually guides the iterates toward the solution satisfying the original KKT conditions: $$\nabla_x L(x^*, \lambda^*, z^*) = 0$$
$$c(x^*) = 0$$
$$x_i^*z_i^* = 0$$
Thus, free mode may be viewed as an aggressive convergence-acceleration phase that prioritizes rapid reduction of the KKT error, whereas monotone mode serves as a safeguard mechanism that restores convergence by enforcing a more disciplined progression toward the central path and the final optimal solution. 






