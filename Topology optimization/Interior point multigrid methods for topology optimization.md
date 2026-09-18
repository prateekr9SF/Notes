## Paper

**Title:** _Interior point multigrid methods for topology optimization_  
**Authors:** **B. Maar and V. Schulz**  
**Journal:** _Structural and Multidisciplinary Optimization_, 2000, Vol. 19, pp. 214–224.

### Summary

This paper presents an early attempt to combine **nonlinear interior-point optimization with multigrid methods** for structural topology optimization. The main motivation is computational scalability. Conventional topology optimization approaches repeatedly alternate between a complete structural analysis and an optimization update. Maar and Schulz instead propose solving the structural equilibrium and optimization problem **simultaneously**, using an interior-point formulation whose resulting linear systems are solved efficiently using multigrid methods.

The paper is especially notable because it recognizes a computational issue that remains central to large-scale topology optimization: the cost is not determined only by the optimizer, but also by repeatedly solving large structural systems and the coupled linear systems arising from the optimization algorithm.

### Motivation and conventional topology optimization

The authors work within the **homogenization approach to topology optimization**, where the structural material distribution is represented through a spatially varying density-like quantity. The objective considered in the paper is minimum compliance subject to a prescribed amount of material and upper and lower bounds on the material variable.

At the time, a common numerical strategy was essentially a nested or "black-box" procedure. For every optimization iteration, the structural equilibrium problem is first solved completely. The objective and sensitivity information are then evaluated, the optimizer updates the material distribution, and another complete structural analysis is performed. MMA and related sequential optimization techniques were prominent examples of algorithms used within this framework.

The authors identify two scalability problems with this approach. First, the structural analysis must be completely solved during every optimization iteration. Second, the convergence behavior of many optimization methods can deteriorate as the number of discretized design variables increases. Together, these effects make finely discretized topology optimization computationally expensive.

### Simultaneous analysis and optimization

The central idea of the paper is therefore to **avoid eliminating the structural state variables from the optimization problem**.

Instead of treating the structural displacement as an implicit function of the density distribution, both displacement and material variables remain part of the optimization system. Structural equilibrium is then enforced simultaneously with the optimization conditions. In modern terminology, this is closely related to what is commonly called a **simultaneous analysis and design (SAND)** formulation.

This is fundamentally different from the conventional nested approach. The authors' goal is to avoid repeatedly solving the elasticity problem to full convergence inside every optimization iteration. Instead, the structural equations and optimization equations are handled together as one coupled system.

The authors argue that this simultaneous formulation creates a system whose mathematical structure can be exploited by multigrid algorithms. Their objective is ultimately to obtain computational complexity that scales approximately linearly with the number of unknowns.

### Direct discretization

The paper adopts a **direct discretization approach**. Rather than first deriving an infinite-dimensional optimization algorithm and subsequently discretizing individual equations, the state and design variables are discretized directly, producing a finite-dimensional nonlinear optimization problem.

The authors argue that this provides useful structural properties for the numerical optimization problem. In particular, discretization and optimization are naturally separated, while the resulting discrete system possesses symmetry structures that can be exploited computationally. The remainder of the method is therefore developed directly for the discretized topology optimization problem.

### Interior-point optimization

The density variables have prescribed upper and lower bounds. Rather than explicitly enforcing these inequalities at every iteration, the authors introduce an **interior-point method**.

The basic idea is that the optimization trajectory remains inside the allowable density range while gradually approaching the bounds as optimization progresses. A barrier parameter controls how strongly the algorithm stays away from those limits. As that parameter is reduced, the solution approaches the original bound-constrained topology optimization problem.

At every nonlinear iteration, a Newton-type update is computed. This produces a large coupled linear system containing the structural, material, and optimization variables. The resulting system has the characteristic **KKT/saddle-point structure** associated with constrained optimization.

This is the key transition in the paper: topology optimization is effectively transformed into a sequence of large structured linear algebra problems.

### Primal and primal-dual formulations

The authors develop both **primal and primal-dual interior-point formulations**.

In the primal formulation, logarithmic barrier terms are introduced directly for the upper and lower material bounds. One computationally attractive feature is that an important block associated with the density variables is diagonal, positive definite while sufficiently interior to the bounds, and therefore inexpensive to invert. This property becomes particularly useful when constructing the multigrid solver.

The paper also derives a primal-dual formulation using additional variables associated with the material bounds. After eliminating these additional variables, the resulting linear system has almost the same structure as the primal system. The authors note that previous interior-point literature generally reported better convergence behavior for primal-dual formulations.

However, the numerical implementation presented in this particular paper uses only the **primal formulation**. Implementation and comparison of the primal-dual version are left for future work.

### Why multigrid?

The coupled KKT systems produced by the interior-point method can become very large as the topology optimization mesh is refined. The authors therefore use **multigrid methods** to solve these systems iteratively.

They describe multigrid as particularly attractive because, for suitable problems, its computational complexity can scale linearly with problem size. They explicitly contrast this with direct methods and conventional iterative methods, arguing that multigrid is preferable for sufficiently large problems when computational speed is important.

Rather than solving only the elasticity system using multigrid, the important contribution here is to apply multigrid to the **entire coupled optimization system**.

### The KKT system and saddle-point problem

The linear systems generated by the interior-point Newton iteration are saddle-point systems. Standard multigrid smoothers such as straightforward Jacobi, Gauss-Seidel, or ILU cannot simply be applied to the entire coupled system. Consequently, the authors develop a specialized smoothing procedure.

They examine the problem from the perspective of **range-space and null-space methods**. Their approach ultimately favors a null-space formulation because it allows existing efficient methods for solving the structural stiffness matrix to serve as building blocks for the optimization solver.

This is an important computational insight: rather than designing a completely new solver for the full optimization system, the method attempts to leverage algorithms already developed for the underlying elasticity problem.

### Transforming smoothers

The central multigrid technique used in the paper is the **transforming smoother**.

The idea is to transform the saddle-point system into a form for which conventional smoothing operations can be applied effectively. Exact inverses of the structural operators would be too expensive, so approximate inverses are used instead. These approximate inverses can themselves be generated using familiar structural-analysis techniques such as ILU, Jacobi, or Gauss-Seidel iterations.

The resulting simultaneous smoother updates the density, displacement, adjoint, and volume-constraint variables in a coordinated fashion. Importantly, the algorithm exploits the fact that the density-related block is diagonal and therefore inexpensive to invert.

Thus, the multigrid method is not simply accelerating an FE solve embedded within topology optimization. It is being used as the linear solver for the **coupled Newton/KKT system generated by the optimizer itself**.

### Implementation and computational considerations

The implementation is built on the **UG multigrid toolbox**, which supports PDE discretization and multigrid solution methods in both two and three dimensions and on sequential and parallel computer architectures.

One particularly interesting implementation decision concerns sensitivity information. Reassembling derivatives of the stiffness matrix whenever a matrix-vector product is needed would be expensive. The authors therefore store the required stiffness-matrix derivatives explicitly.

This increases memory consumption substantially—the additional storage is approximately **two to three times that required for the elasticity equations**—but the authors report that the corresponding matrix-vector operations become roughly **100–200 times faster**.

This highlights a recurring trade-off in large-scale topology optimization: **memory is deliberately exchanged for reduced assembly and computational cost**.

### Convergence strategy

The authors do not solve every linearized Newton system to extremely high accuracy. Instead, the multigrid solver reduces the initial linear-system residual by roughly three orders of magnitude. With the observed multigrid convergence rates, this generally requires around **four to seven multigrid cycles per nonlinear iteration**.

The barrier parameter is progressively reduced as the nonlinear iterations proceed.

The line-search procedure is also designed to reduce computational expense. Evaluating the complete nonlinear residual repeatedly during a line search would require repeated finite-element assembly. Instead, the authors evaluate only part of the residual that they consider representative of the strongest nonlinear behavior. They explicitly acknowledge that this heuristic sacrifices a theoretical guarantee of global convergence, although it performed effectively in their numerical experiments.

### Numerical demonstration

The method is demonstrated on a **cantilever topology optimization problem**. The structure is fixed along its left boundary and subjected to a downward force near the lower-right corner. The available material is constrained to half of the design-domain volume.

The discretization uses **8192 bilinear elements** for the structural state. The density field is represented continuously to suppress checkerboard patterns. Altogether, the resulting nonlinear optimization problem contains **41,725 primal and dual variables**.

The barrier parameter is reduced over 45 nonlinear iterations, after which approximately another ten iterations are required to satisfy the specified residual tolerance. Each nonlinear iteration uses seven multigrid V-cycles operating across six grid levels, with a reported multigrid convergence rate of approximately 0.2. The approximate elasticity solve used within the smoother is based on ILU decomposition.

The authors also note that their software was designed primarily for unstructured grids and therefore could not fully exploit the structured mesh used in the example. They consequently expected that substantial additional computational improvements were possible.

### Optimized topology

The figures on page 10 show the resulting density distributions for two different material interpolation choices. The first produces a comparatively diffuse topology containing considerable intermediate-density material, while the second produces much more clearly defined structural members and void regions.

The authors report that the latter topology qualitatively agrees well with analytical solutions previously reported for similar cantilever problems. The minimum density is kept above zero to prevent the structural stiffness matrix from becoming singular.

### Overall conclusions

The principal contribution of the paper is the demonstration that **multigrid methods can be applied directly to the coupled systems arising from large-scale structural topology optimization**, rather than merely being used as an accelerator for a conventional nested FE analysis.

The authors argue that their nonlinear interior-point formulation exposes a structure that makes simultaneous multigrid solution possible. Based on their numerical results, they characterize the resulting approach as having **linear overall complexity with respect to the number of unknowns**.

The broader computational message is particularly significant: instead of repeatedly performing a fully converged structural solve followed by an optimization update, the analysis and optimization variables can be treated simultaneously, and the resulting KKT system can be attacked with a scalable iterative solver.

At the same time, the paper represents an early demonstration rather than a comprehensive large-scale validation. The numerical results use the primal formulation, a single two-dimensional cantilever problem, a single load case, and homogeneous material. The authors identify **primal-dual implementation, trust-region globalization, local mesh refinement, three-dimensional problems, multiple load cases, and more general materials** as important directions for subsequent work.

