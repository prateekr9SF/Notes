To oversome thIn IPOPT, the solution of the linear system arising from the Newton linearization of the perturbed KKT conditions constitutes the dominant computational cost. This system takes the symmetric indefinite saddle-point form $$
\begin{bmatrix}
\nabla^2 \mathcal{L}(x,\lambda) + \Sigma & A^T \\
A & -D
\end{bmatrix}
\begin{bmatrix}
\Delta x \\
\Delta \lambda
\end{bmatrix}
=
-
\begin{bmatrix}
r_{\text{dual}} \\
r_{\text{prim}}
\end{bmatrix}
$$

where $\nabla^2 \mathcal{L}(x, \lambda)$ is the Hessian of the Lagrangian, $A = \nabla g(x)$ is the constraint Jacobian, and $\sum,D$ are diagonal matrices arising from barrier terms and bound constraints. Due to the large-scale sparse, and indefinite nature of this system, IPOPT relies on robust sparse solvers such as Intel MKL PARDISO. 

PARDISO is a high-performance sparse direct solver based on a super nodal factorization approach, which efficiently exploits sparsity patterns and modern memory hierarchies. For symmetric indefinite systems such as the KKT matrix, PARDISO performs a factorization of the form $$PAP^T = LDL^T$$ where $P$ is the permutation matrix obtained from a fill-reducing reordering (e.g METIS), $L$ is a lower triangular matrix, and $D$ is a block diagonal matrix containing $1 \times 1$ and $2 \times 2$ pivot blocks to handle indefiniteness. The use of symmetric weighted matchings and reordering strategies improves both numerical stability and sparsity patters during factorization.

A key strength of PARDIO is its multithreaded parallelism and cache-efficient supernode structure, which allows it to achieve high performance on shared-memory architectures. The factorization phase (symbolic + numerical) is followed by a forward and backward substitution steps to compute the Newton direction $(\Delta x, \Delta \lambda)$. In the context of IPOPT, repeated solves with similar sparsity pattern allow reuse of symbolic factorizations, significantly reducing computational cost across iterations. 

To ensure numerical stability when solving the KKT system, IPOPT may apply regularization to the Hessian block, modifying it as $$ \nabla^2 \mathcal{L}(x, \lambda) \rightarrow \nabla^2 \mathcal{L}(x, \lambda) + \delta I$$
where $\delta > 0$ is adaptively chosen. This is particularly important for handling near-singular or ill-conditioned systems, which frequently arise in large-scale PDE-constrained optimization problems.

Furthermore, PARDIO provides advanced features such as scaling, iterative refinement, and pivot perturbation, which enhance robustness when dealing with highly ill-conditioned systems. These capabilities are especially valuable when dealing with highly ill-conditioned systems. These capabilities are especially valuable in interior point methods, where the KKT matrix can become increasingly ill-conditioned as the barrier parameter $\mu \rightarrow 0$. 

## Numerical conditioning

In primal-dual interior point methods, the Newton system is derived from the perturbed KKT conditions, in which complementarity is enforced through $$ s_iz_i = \mu$$
for $i = 1,....,n$. As $\mu \rightarrow 0$, the iterates approach the true KKT conditions $s_i z_i = 0$, implying that for each pair $(s_i, z_i)$, at least one component much approach zero. This behavior introduces strong asymmetry in the scaling of the primal and dual variables, which is the primary source of ill-conditioning. 

To see this, consider the linearization of the complementarity condition: $$S \Delta z + Z \Delta s = \mu e - Se$$
where $S = diag(s)$ and $Z = diag(z)$. As $mu \rightarrow 0$, some components satisfy $s_i \rightarrow 0$ while others satisfy $z_i \rightarrow 0$. Consequently:
	entries of $S$ become very small for active constraints
	entries of $Z$ become very small for inactive constraints
	
This leads to a system in which the diagonal matrices $S$ and $Z$ contain entries spanning many orders of magnitude, causing severe scaling disparities. 

When this system is reduced to the augmented KKT form solved in IPOPT $$\[
\begin{bmatrix}
\nabla^2 \mathcal{L}(x,\lambda) + \Sigma & A^T \\
A & -D
\end{bmatrix}
\]$$
the matrices $\sum$ and $D$ arise from the elimination of $\Delta s$ and $\Delta z$, and typically involve terms of the form $\sum \sim ZS^{-1}$ and $D \sim S Z^{-1}$.  As a result, if $s_i \rightarrow 0$, then $Z_i/s_i \rightarrow \infty$ and if $z_i \rightarrow 0$, then $S_i/z_i \rightarrow \infty$. 

Thus, the diagonal entries of $\sum$ and $D$ can become arbitrarily large, leading to a KKT matrix with widley varying magnitides across its entries. This produces a high condition number, making the system increasingly difficult to solve accurately using finite-precision arithemetic. 

