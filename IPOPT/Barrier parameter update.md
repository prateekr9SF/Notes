In primal-dual interior point methods such as IPOPT, the barrier parameter $\mu$ governs the relaxation of the complementarity conditions through the perturbed relation $s_iz_i = \mu_i$, and its update plays a central role in determining both convergence speed and robustness.

Several strategies have been proposed to update $\mu$, ranging from conservative monotone reductions to more aggressive adaptive schemes. 

A classical baseline is the monotone (Fiacco-McCormick) strategy, in which the barrier parameter is reduced by a fixed factor once sufficient progress toward the central path is achieved: $$\mu_{k+1} = \sigma \mu_k$$
where $$ 0 <\sigma < 1 $$
typically based on a decrease in the complementarity measure $\frac{s^t z}{n}$. While robust, this approach can be overly conservative. 

More advanced methods dynamically adapt $\mu$ using information from the current iterate. In Mehrotra's predictor-corrector strategy, an affine-scaling (predictor) step is first computed by temporarily settings $\mu = 0$, yielding predicted slack and dual variables $(s_{aff}, z_{aff})$ and an associated affine complementarity measure: $$ \mu_{aff} = \frac{s^T_{aff}z_{aff}}{n}.$$

This measure is then used to define a centering parameter: $$\sigma = \big(\frac{\mu_{aff}}{\mu_k} \big)^3$$
which determines how strongly the subsequent corrector step enforces centrality. The updated barrier parameter is then implicitly driven toward $\mu_{k+1} \approx \sigma \mu_k$. This approach allows large, aggressive steps when far from solution while maintaining stability near optimality. 

The LOQO strategy,  originally proposed by Vanderbei, also employs a predictor-corrector framework but introduces a more explicit coupling between the barrier parameter and the primal-dual step. In LOQO, the complementarity condition is modified to incorporate both affine and centering components, and the barrier parameter is updated using a rule of the form: $$\mu_{k+1} = \theta \frac{s^T z}{n},$$
where $\theta \in (0,1)$$ is chosen adaptively based on step acceptance and progress toward feasibility. Unlike purely monotone strategies, LOQO allows non-monotone updates of $\mu_{k}$, enabling more flexible progress along the central path while maintaining numerical stability through safeguards on step sizes and iterates. 

Finally, IPOPT implements a quality-function-based approach for updating the barrier parameter, in which $\mu$ is selected to balance progress in primal feasibility, dual feasibility, and complementarity. Specifically a quality function $\phi(\mu)$ is defined to measure the overall progress of the algorithms, typically involving norms of the primal residual $||g(x) - s||$, dual residual $||\nabla_x \mathcal{L}||$, and complementarity for large-scale, highly nonlinear problems. 

