## Paper

**Title:** _Benchmarking optimization solvers for structural topology optimization_  
**Authors:** **Susana Rojas-Labanda and Mathias Stolpe**  
**Journal:** _Structural and Multidisciplinary Optimization_, 2015, Vol. 52, pp. 527–547.

### Summary

This paper presents a systematic benchmark of several optimization algorithms for finite-element-based structural topology optimization. The central question is whether specialized algorithms traditionally used in topology optimization, such as **Optimality Criteria (OC), MMA, and GCMMA**, actually offer an advantage over general-purpose nonlinear optimization algorithms such as **IPOPT, SNOPT, and FMINCON**. To avoid drawing conclusions from only a few canonical examples, the authors construct a relatively large benchmark library containing minimum-compliance, minimum-volume, and compliant-mechanism problems over several mesh resolutions and geometric configurations.

The motivation is particularly important from a computational perspective. Discretized topology optimization produces large-scale, nonlinear and generally non-convex optimization problems, so many numerical optimization strategies are potentially applicable. While MMA, GCMMA, and OC are well established in the topology optimization community, interior-point and sequential quadratic programming methods have been developed extensively for general nonlinear programming. The paper therefore asks whether these more general optimization methods can be competitive in structural topology optimization.

### Nested versus SAND formulations

A major part of the paper compares two fundamentally different ways of formulating topology optimization: the **nested formulation** and **Simultaneous Analysis and Design (SAND)**.

In the conventional nested formulation, the structural state is solved for a given material distribution during each optimization evaluation. This substantially reduces the number of optimization variables and constraints, but the repeated structural analyses and sensitivity calculations can be expensive. Computing second-order information is particularly costly because it involves operations associated with the structural system.

In the SAND formulation, structural displacements and design variables are treated simultaneously as optimization variables, while structural equilibrium is imposed directly as a constraint. This makes gradients and Hessians easier to construct and results in a sparse Hessian structure, but dramatically increases the size of the nonlinear optimization problem. Consequently, SAND exchanges repeated nested structural solves for a much larger constrained optimization system.

The authors examine both formulations whenever the solver permits it. MMA, GCMMA, and OC are primarily applied to nested formulations, whereas general-purpose solvers such as IPOPT, SNOPT, and FMINCON can accommodate the equality constraints required by SAND.

### Topology optimization formulation

All benchmark problems use a density-based topology optimization framework with **SIMP material interpolation and density filtering**. The density filter is used to regularize the problem and suppress checkerboard patterns, while SIMP penalization encourages the solution toward solid and void regions. The authors deliberately keep this part of the formulation fixed so that differences in performance can be attributed primarily to the optimization algorithms rather than differences in topology parameterization or regularization.

The benchmark considers three classes of problems:

- **Minimum compliance:** distribute a prescribed amount of material to maximize structural stiffness.
    
- **Minimum volume:** minimize material usage while satisfying a compliance requirement.
    
- **Compliant mechanism design:** distribute material to produce a desired mechanical displacement response.
    

These problems provide significantly different optimization characteristics, allowing the authors to test whether conclusions about a solver remain valid across different topology optimization formulations.

### Optimization algorithms

The specialized topology optimization algorithms considered are **OC, MMA, and GCMMA**. MMA and GCMMA construct sequential approximations of the nonlinear problem, while GCMMA introduces additional safeguards intended to provide global convergence toward an optimality point. OC is more specialized and is applicable only to certain problem structures.

The general-purpose algorithms are **IPOPT, SNOPT, and FMINCON**. IPOPT is a primal-dual interior-point method intended for large nonlinear optimization problems, while SNOPT employs sequential quadratic programming. These methods can handle both equality and inequality constraints, making them suitable for SAND formulations. IPOPT and FMINCON can also exploit second-order information in appropriate formulations.

An important implementation detail is that **IPOPT uses limited-memory BFGS when solving the nested formulation**, because computing the exact Hessian is too expensive. In the SAND formulation, however, the exact Hessian can be exploited much more conveniently. This distinction becomes important when interpreting the numerical results.

### Convergence and stopping criteria

A particularly useful aspect of this paper is its treatment of optimization convergence. The authors emphasize that comparing algorithms simply according to whether they terminate is insufficient. Different optimization packages use different internal definitions, scalings, and norms for their stopping criteria. The authors therefore independently evaluate the **KKT optimality error** after optimization to provide a consistent measure across algorithms.

This has an important effect on the apparent performance of the solvers. For the minimum-compliance problems, tightening the acceptable KKT tolerance significantly reduces the success rate of MMA and GCMMA, whereas IPOPT and SNOPT are much less sensitive to this change. The paper therefore demonstrates that an optimization algorithm can produce a topology that visually appears reasonable without actually satisfying tight optimality conditions.

### Benchmark library

Rather than relying on one or two canonical examples, the authors construct a large collection of problems. For minimum compliance and minimum volume, they use **Michell, cantilever, and MBB-type domains** at several aspect ratios and mesh resolutions. Minimum-compliance cases additionally use volume fractions ranging from 0.1 to 0.5. The original library contains **225 minimum-compliance and 135 minimum-volume problems**.

The compliant-mechanism library contains force inverter, compliant gripper, amplifier, compliant lever, and crimper configurations. Multiple discretizations and volume fractions are considered, resulting in another **150 mechanism-design problems**. The diagrams on page 14 illustrate these five benchmark configurations and their loading, support, and spring arrangements.

Not every case could ultimately be included. The final numerical benchmark contained **121 minimum-compliance, 64 minimum-volume, and 124 compliant-mechanism cases** because several SAND problems exceeded the available memory or the 48-hour computational-time limit. The authors explicitly identify this as evidence of the computational difficulty associated with solving the large systems arising from SAND formulations.

### Performance profiles

The algorithms are compared using **performance profiles**, rather than drawing conclusions from individual test cases. Performance is assessed using several measures: final objective value, number of optimization iterations, number of stiffness-matrix assemblies, and computational time. This allows the authors to distinguish between an optimizer that produces better final designs and one that reaches an acceptable solution more cheaply.

This distinction turns out to be important because no single computational metric tells the entire story.

### Minimum-compliance results

For minimum-compliance problems, the **IPOPT-SAND combination produces particularly strong objective values**. IPOPT with SAND obtains the lowest objective value in approximately half of the benchmark cases. IPOPT in nested form, SNOPT-N, FMINCON-N, FMINCON-S, and OC become increasingly competitive when solutions close to the lowest obtained objective are considered. MMA and GCMMA show weaker performance under the benchmark's optimality requirements.

However, the computational picture is different. The SAND formulation requires considerably more computational time. For minimum-compliance problems, SNOPT-N and OC exhibit much better computational-time performance in the implementations considered. Thus, the formulation producing stronger objective values is not necessarily the formulation that reaches a solution most cheaply.

A particularly significant result is the comparison between IPOPT-S and IPOPT-N. IPOPT-S uses exact second-order information, whereas IPOPT-N uses a limited-memory approximation. The SAND version generally produces better objective values and requires fewer iterations and stiffness assemblies, but its much larger optimization system makes the overall computational time substantially greater.

### Minimum-volume results

The same general behavior appears for minimum-volume problems. IPOPT-S produces strong objective values and demonstrates high robustness across the benchmark. The authors report that it successfully solves almost all of the retained minimum-volume problems. Interestingly, MMA and GCMMA require more iterations and stiffness-matrix assemblies than several of the general-purpose nonlinear solvers for this problem class.

This result challenges the assumption that optimization algorithms specifically developed or widely adopted for structural optimization must necessarily be more computationally efficient for topology optimization.

### Compliant-mechanism results

Compliant-mechanism design proves considerably more difficult than minimum compliance and minimum volume. Solver performance deteriorates overall, making this class of problems particularly useful for evaluating robustness. IPOPT-S again demonstrates strong behavior in terms of objective values and robustness, while some of the other methods struggle to solve a large portion of the benchmark problems.

The authors also observe that OC often terminates because it reaches the maximum number of permitted iterations rather than because its design-change convergence criterion is satisfied. This reinforces their broader argument that solver termination should not automatically be interpreted as optimization convergence.

### Computational bottleneck of SAND

One of the most important computational conclusions is that **SAND's primary weakness is not necessarily optimization quality, but computational expense**. IPOPT-S produces robust solutions and benefits substantially from exact second-order information, but the large number of optimization variables and equilibrium constraints creates a much larger linear algebra problem.

The authors specifically identify the solution of the **large saddle-point system required by interior-point methods** as the expensive operation that must be addressed before SAND becomes competitive for genuinely large-scale topology optimization. They propose the development of efficient iterative linear solvers for these systems as an important direction for future work.

### Limitations

The authors are careful not to generalize the benchmark beyond what was actually tested. All problems use SIMP with density filtering, are two-dimensional, involve relatively simple design domains and single external loads, and use one finite-element type. Stress and displacement constraints are not included. The benchmark also contains primarily medium-scale problems, and the authors explicitly note that solver performance may deteriorate substantially as the number of finite elements and degrees of freedom increases.

This qualification is especially important when interpreting the computational results: the paper establishes the behavior of the algorithms for the benchmark studied, but it does not demonstrate that the same relative behavior necessarily persists for very large three-dimensional topology optimization.

### Overall conclusions

The principal conclusion is that **general-purpose nonlinear optimization algorithms are entirely viable for structural topology optimization**. The benchmark does not support the assumption that specialized approaches such as MMA and GCMMA inherently outperform general nonlinear solvers. In the implementations studied, general solvers are competitive in both efficiency and reliability. GCMMA generally performs better than MMA, but neither consistently dominates the general-purpose alternatives.

The paper also provides strong evidence for the usefulness of **second-order optimization information**. IPOPT applied to the SAND formulation, where the exact Hessian can be exploited, produces the strongest objective-function performance and high robustness across minimum-compliance, minimum-volume, and compliant-mechanism problems. The price is substantial computational cost and memory consumption.

Thus, one of the broader messages of the paper is that **the nonlinear optimizer itself is only part of the computational challenge in topology optimization**. For large problems, the formulation and the associated linear algebra can dominate the cost. In particular, making second-order/SAND approaches practical at large scale ultimately requires scalable methods for solving the large linear systems generated by the optimizer.