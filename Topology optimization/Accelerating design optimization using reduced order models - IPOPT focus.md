The paper is **“Accelerating design optimization using reduced order models” by Youngsoo Choi, Geoffrey Oxberry, Daniel White, and Trenton Kirchdoerfer**. For your purposes, the important part is that it provides a concrete demonstration of using **IPOPT as the nonlinear optimizer for large-scale density-based topology optimization**, with particular attention to the KKT conditions and the cost of repeated structural/adjoint solves.

### Topology optimization + IPOPT

The paper formulates density-based topology optimization as a PDE-constrained nonlinear optimization problem. Element-wise material densities are the design variables, bounded between void and solid, with structural equilibrium imposed through the finite-element residual. The authors consider both **compliance minimization with a mass/volume constraint** and **mass minimization with a stress constraint**. SIMP is used for material interpolation, while filtering is used to suppress checkerboarding.

What is particularly relevant is their choice of optimizer. The authors note that topology optimization commonly uses **OC, MMA, and CONLIN**, but their interest is specifically in optimization algorithms that converge to a point satisfying the **Karush–Kuhn–Tucker (KKT) conditions**. They therefore focus on interior-point methods and use **IPOPT throughout their numerical topology-optimization experiments**.

In their interpretation of IPOPT, the optimizer solves a sequence of barrier problems. Convergence is characterized using the KKT residual, incorporating **stationarity, primal feasibility, and complementarity**. Importantly, the authors use the IPOPT KKT residual not merely as a stopping criterion but as a measure of how close the current topology is to an optimum. The paper gives IPOPT's scaled KKT norm and notes that a large KKT residual indicates that the design is still far from an optimum, whereas a small value indicates proximity to an optimal point.

This becomes central to their computational strategy. Early in an IPOPT optimization, when the KKT error is relatively large, they argue that the structural and sensitivity linear systems **do not need to be solved to very high accuracy**. As IPOPT approaches convergence, the linear solves are progressively tightened. Thus, IPOPT's nonlinear convergence state controls the required accuracy of the underlying topology-optimization PDE solves.

Their ROM strategy consequently ties the allowable linear-solver residual directly to the IPOPT KKT residual. In simplified form, the philosophy is

large IPOPT KKT error⇒inexact structural/adjoint solves acceptable,\text{large IPOPT KKT error} \quad\Rightarrow\quad \text{inexact structural/adjoint solves acceptable},

whereas

small IPOPT KKT error⇒accurate structural/adjoint solves required.\text{small IPOPT KKT error} \quad\Rightarrow\quad \text{accurate structural/adjoint solves required}.

For example, their PCG tolerance is explicitly made a function of the KKT residual. The paper states that this permits less precise PCG solutions while the topology is far from optimal and increasingly accurate solutions as IPOPT approaches convergence.

### The actual topology-optimization problems

The paper contains three particularly useful IPOPT examples.

For the **3D cantilever compliance problem**, they test meshes containing **3,000, 24,000, and 192,000 design variables**. The objective is compliance with a mass constraint, SIMP uses s=3s=3, and **IPOPT is run with a convergence tolerance of 10−610^{-6}**.

The 24,000-DV case, for example, required 180 IPOPT iterations for the conventional approach versus 168 and 108 for the two ROM approaches. All reached KKT residuals below approximately 10−610^{-6} and essentially the same compliance.

They then solve a much larger **3D wind-turbine blade topology optimization with 414,979 design variables**. Again, this is compliance minimization subject to a mass constraint, with SIMP s=3s=3, and IPOPT uses a 10−610^{-6} convergence threshold.

This example is especially interesting because reducing the cost of the structural solves does **not necessarily reduce the number of IPOPT iterations**:

|Method|IPOPT iterations|KKT norm|Linear-solve time|
|---|--:|--:|--:|
|Conventional|664|9.82×10−79.82\times10^{-7}|1.70 h|
|ROM + QR|1092|8.71×10−78.71\times10^{-7}|0.55 h|
|ROM + SVD|934|7.47×10−77.47\times10^{-7}|0.48 h|

Despite requiring **more IPOPT iterations**, the accelerated methods dramatically reduce total computational cost because each sequence of structural/sensitivity solves becomes much cheaper. All approaches converge to the same compliance of 2.61.

### Stress-constrained topology optimization

This is probably the most relevant example if you're thinking about your CalTop stress-constrained cases.

The authors solve an **L-bracket mass-minimization problem subject to a stress constraint**. It contains **102,400 design variables**, uses von Mises stress aggregated using a **pp-norm with p=8p=8**, SIMP s=3s=3, stress relaxation/penalization q=0.5q=0.5, and a Helmholtz density filter. Again, **IPOPT is used with a convergence threshold of 10−610^{-6}**.

The IPOPT iteration counts are substantial:

|Method|IPOPT iterations|KKT norm|Optimal mass|
|---|--:|--:|--:|
|Conventional|4,788|7.78×10−77.78\times10^{-7}|0.38|
|ROM + QR|3,670|6.00×10−76.00\times10^{-7}|0.38|
|ROM + SVD|3,494|9.83×10−79.83\times10^{-7}|0.38|

All three therefore reach essentially the same design objective while satisfying the specified KKT tolerance. The accelerated methods cut linear-solve wall time from **1.5 h to about 0.7 h**.

### The main point for IPOPT-based topology optimization

The paper's most useful message is not simply **“IPOPT can solve topology optimization.”** It demonstrates something more important for large-scale implementations:

**IPOPT's KKT convergence can be coupled to the accuracy demanded from the underlying finite-element and sensitivity solves.**

A conventional implementation might solve

K(ρ)u=fK(\rho)u=f

and its adjoint to a fixed tight tolerance at **every IPOPT iteration**. This paper argues that this is unnecessarily expensive. Early IPOPT iterations can tolerate relatively inaccurate PDE solutions; high-accuracy solves become important only as the KKT residual decreases.

This is particularly significant because the authors identify the sequence of large sparse linear systems as the dominant computational expense. In one example, linear solves account for roughly **81% of the total topology-optimization cost**.

One caution is important: the authors explicitly acknowledge that their choice of inexactness parameters is **heuristic**, and they state that further theoretical work is needed to understand how inexact PDE solves affect interior-point convergence.

For an SMDO literature-review discussion centered on **large-scale topology optimization with IPOPT**, this paper is therefore useful evidence that interior-point methods can be applied to problems with **hundreds of thousands of density variables**, including stress-constrained formulations, but that scalability depends heavily on reducing the cost of the repeated state and sensitivity linear solves rather than on IPOPT alone.