Depending on the strength of the physical coupling between the involved single-physics fields in a multi-physics simulation, a time step of the overall partitioned simulation can either be done with only a small and fixed number of calls of time steps in each involved solver of requires an iterative procedure to achieve convergence to the monolithic solution of the coupled system in each time step. 

Accordonly, preCICE offers both possibilites: explicit coupling schemes come with a fixed number of solver calls per time step, implicit coupling schmes iteratie over a coupling equation until convergence 

In the following we assume that we have two involved solvers. Their routines for a single time step induce mappings $S_1$ and $S_2$, which map elements of vecto spaces $X_1$ and $X_2$ describing data at the coupling surface. 

Hereby, the outut of $S_1$ is of the type that is required as an input by $S_2$ and vice versa: $$S_1: X_1 \rightarrow X_2$$
and $$ S_2: X_2 \rightarrow X_1$$
Many partitioned coupling formulations are based on such a setting, among them all Dirichlet-Neumann type couplings. 

As an example, fluids and structures are usually coupled this way with displacements and velocities at the wet surface of the structure being the input for the flow solver that delivers forces exerted on the structure as an output. 

The structure solver takes these forces as an input and computes displacements and velocities as an output. This way both kinematic (equality of forces) and the dynamic (equality of velocities and displacements) boundary conditions are fulfilled. 

## Explicit coupling scheme

These are the conventional staggered scheme and the parallel staggered scheme. The conventional staggered scheme first executes the time step from $t_n$ to $t_{n+1}$ using old time step values $x_1^{(n)}$ at the coupling surface to achieve $x_2^{(n+1)}$. Afterwards, $x_2^{(n+1)}$ acts as boundary values for the $n$th time step of the second solver $S_2$: $$ x_2^{(n+1)} = S_1^{(n)}(x_1^{(n)})$$
and $$ x_1^{(n+1)} = S_2^{(n)}(x_2^{(n+1)})$$
This implies a staggered execution of the two solvers which is not optimal in terms of load balancing and maximizing parallelism. 

The parallel scheme removes this disadvantage by suing old time step values $x_1^{(n)}$ and $x_2^{(n)}$ as an input for both solvers. Thus, there is no dependnece beween the solver steps which allows for interfield parallelism: $$ x_2^{(n+1)} = S_1^{(n)}(x_1^{(n)})$$ and $$ x_1^{(n+1)} = S_2^{(n)}(x_2^{(n)})$$
Both schemes yield consistent time steps but potentially induce instabilites that cannot be removed by time step length reduction.  In such cases, iterative methods have to be used that fuly recover the monolithic solution by iteratively executing the two solvers until convergnece.

### Implicit coupling schemes

These have to be more than just iterative versions of the explicit coupling schemes since instabilities of the time stepping using explicit coupling schemes typically occur if and only if the respective explicit scheme is unstable. 

However, since all implicit coupling schemes in preCICE are based on fixed-point iterations using the conventional staggered of the parallel scheme, we first shortly look at these before introducing the stabilization and convergence improvememnt methods available in preCICE. 

The fixed point iteration cooresponding to the conventional staggered scheme reads: $$x_2^{(n+1), i+1} = S_1^{(n)}(x_1^{(n+1),i})$$ and $$ x_1^{(n+1), i+1} = S_2^{(n)}(x_2^{(x+1), i+1})$$
In the vector form, we have:

$$
\begin{pmatrix}
x_1^{(n+1)} \\
x_2^{(n+1)}
\end{pmatrix}
=
\begin{pmatrix}
0 & S_2^{(n)} \\
S_1^{(n)} & 0
\end{pmatrix}
\begin{pmatrix}
x_1^{(n+1)} \\
x_2^{(n+1)}
\end{pmatrix}
\qquad \text{(Vec-system).}
$$
To solve this fixed point iteration in a robust, stable and efficient way, preCICE provides imple underrelaxation, adpative Aitken underrelaxation and various sophisticated quasi-Newton solvers. All these can be applied to basically any time of fixed-point equation. 

Note that for the Vec system shown above, a suitable scaling of forces and displacements is essential. We usually use a scaling of both such that the norms of the force and displacement vector are equal. This seems to be robust but not optimal. 

All fixed-point equation solvers in preCICE are defined as a combination of a fixed-point iteration and a so-called postprocessing step modifying the result of the fixed-point iteration. The simplest solvers provided are underrelaxed fixed point iterations reading. For a generic fixed point: $x = H(x)$ , we have $$ x^{(i+1)} = H(x^i) + (\omega -1)(H(x^i) - x^i)$$
with $\omega \in \mathbb{R}$ and $0 < \omega \leq 1$.

For $\omega$, preCICE offers the choice of either using a fixed user-defined value starting with a user-defined value and adapting it throughout the iterations using [[Aitken underrelaxation]]: $$ x^{(i+1)} = H(x^i) + (\omega^i -1)(H(x^i) - x^i)$$

with $$ \omega^i = \omega^{(i-1)} \frac{(r^{i-1})^T (r^i-r^{i-1})}{||r^i - r^{i-1} ||_2^2}$$
with $$ r^j: H(x^j) - x^j$$
While underrelaxation is well-suited for easy, stable problems, [[quasi-Newton solvers]] are more powerful for diificult caes and in particular for the parallel fixed-point  iteration, reffered here as the vec system, that requires a sophisticated method to achieve a convergence that is better than twice as slow as the staggered coupling (add ref). 
The quasi-newton methods in preCICE can also be derived from a fixed point equation solver view, where they are refered to as [[Anderson acceleration]]. Basically, all quasi-Newton methods offered by preCICE accelerate the fixed pint iteration by a subsequent Newton step $$x^{(k+1)} = H(x^k) - J_R^{-1} (H(x^k) - x^k)$$. The approximate inverse of the Jacobian can be calculated via preCICE in different ways that are all based on the secant equation: 

$$
\hat{J}_{k}^{-1} V_k = W_k
$$

with the matrices $(V_k)$ and $(W_k)$ being composed of columns that are
differences in $(\tilde{x})$ and $(r)$ collected throughout the previous iterations
within the current time step:

$$
W_k =
\left[
\Delta \tilde{x}^{k},
\Delta \tilde{x}^{k-1},
\ldots,
\Delta \tilde{x}^{1}
\right],
\qquad
\text{with }
\Delta \tilde{x}^{i}
=
\tilde{x}^{i}
-
\tilde{x}^{i-1},
$$

$$
V_k =
\left[
\Delta r^{k},
\Delta r^{k-1},
\ldots,
\Delta r^{1}
\right],
\qquad
\text{with }
\Delta r^{i}
=
R(x^{i})
-
R(x^{i-1}).
$$

More on this later for the computer and fluids paper. 


