
## Paper

**Title:** _Topology Optimization Benchmark Problems for Assessing the Performance of Optimization Algorithms_  
**Authors:** **Graeme J. Kennedy and Yicong Fu**  
**Conference:** AIAA SciTech Forum, 2021.

### Summary

This paper develops a broad **benchmark suite for evaluating optimization algorithms used in density-based topology optimization**. Rather than proposing a new topology optimization formulation, Kennedy and Fu focus on an important computational question: **how reliably do different nonlinear optimization algorithms perform across different classes of topology optimization problems?**

The study is considerably broader than simply testing minimum-compliance problems. The benchmark includes **mass-constrained compliance minimization, stress-constrained mass minimization, mass- and stress-constrained compliance minimization, and mass- and frequency-constrained compliance minimization**. These formulations are tested on both structured and unstructured meshes and across conventional and non-conventional design domains. In total, the benchmark contains **108 two-dimensional and 72 three-dimensional domain/mesh combinations**.

A major message of the paper is that optimizer behavior in topology optimization is highly dependent on the mathematical structure of the problem. An optimizer that performs well for compliance minimization does not necessarily behave similarly once stress or frequency constraints are introduced.

### Motivation and literature context

The authors motivate the work by noting that the performance of optimization algorithms becomes increasingly important as topology optimization problems grow in size. Large-scale topology optimization requires repeated structural analyses, sensitivity calculations, and optimization updates, making both the analysis solver and optimizer important components of overall computational performance.

The paper builds particularly on the earlier benchmarking study of **Rojas-Labanda and Stolpe [33]**, which compared several algorithms for density-based topology optimization, including OC, MMA, GCMMA, IPOPT, MATLAB's FMINCON, SNOPT, and simultaneous analysis and design formulations. Kennedy and Fu argue that this earlier benchmark focused primarily on compliance and mechanism-design problems. Their benchmark deliberately expands the range to include **stress- and natural-frequency-constrained optimization**, which introduce different mathematical structures and additional challenges for nonlinear optimizers.

An important methodological issue is that different optimization algorithms use different stopping criteria and KKT norms, making direct convergence comparisons difficult. The authors therefore impose a **fixed computational budget of 1000 optimization iterations** rather than requiring each optimizer to satisfy its own convergence criterion. They acknowledge that this is not perfectly fair because the computational cost of an individual optimization step varies among algorithms. However, they argue that for their benchmark problems the dominant computational expense comes from structural linear solves and eigenvalue analyses rather than the optimizer itself.

### Topology optimization formulation

The benchmark uses **node-based design variables** together with a spatial partition-of-unity density filter. The design variables are filtered to produce the physical density field used for structural analysis. Because the filter coefficients are non-negative and each row sums to one, bounds imposed on the design variables are also inherited by the filtered densities.

Material stiffness is interpolated using the **RAMP penalization scheme**, while the mass matrix is interpolated linearly without penalization. Sensitivities with respect to the filtered densities are mapped back to the underlying design variables through the transpose of the filter matrix.

This provides a common topology optimization parameterization for all of the benchmark problems so that differences in performance can be attributed primarily to the problem formulation and optimization algorithm rather than to different topology parameterizations.

### Compliance formulation

Compliance is used as the structural objective in several benchmark problems. Since the structural problem is linear, compliance can be obtained directly from the equilibrium displacement solution.

An important computational property is that the compliance derivative can be calculated directly from the displacement vector. Consequently, **no additional adjoint structural solve is required for compliance sensitivity**.

This makes compliance minimization computationally simpler than some of the other benchmark formulations and provides a useful baseline for assessing optimizer performance.

### Frequency constraints

The natural-frequency problem introduces substantially more computational complexity. Instead of directly constraining the minimum natural frequency, the authors formulate the requirement through the positive semi-definiteness of a matrix involving the stiffness and mass matrices.

They then approximate this condition using an aggregate based on the smallest eigenvalues. Only the **eight smallest eigenvalues** are retained, avoiding a full eigenvalue decomposition, which would be computationally impractical for large problems. These eigenvalues are calculated using a Lanczos method implemented through ARPACK.

The motivation for this aggregation is particularly important: eigenvalue optimization can become difficult when eigenvalues become repeated or closely spaced. The aggregate provides a smoother optimization constraint and avoids some of the difficulties associated with multiple eigenvalues.

Nevertheless, the eigenvalue solution remains expensive. This computational cost ultimately prevents the authors from including the three-dimensional frequency-constrained problems in their benchmark results.

### Stress constraints

The stress-constrained problems are another major component of the benchmark. The authors emphasize that stress constraints introduce additional difficulties beyond conventional compliance-based topology optimization.

Stresses calculated at element quadrature points are reconstructed at the nodes using **superconvergent patch recovery (SPR)**. This reconstruction uses a least-squares fit across adjacent elements to address stress discontinuities between elements and reduce stress-recovery error.

Rather than imposing thousands of individual local stress constraints, the nodal stresses are combined into a **single KS aggregate constraint**. A multiplicative stress-relaxation factor is also introduced to address the well-known stress-singularity problem associated with vanishing material densities. The relaxation constant used in the benchmark is 0.1.

Unlike compliance, calculation of the stress-aggregate gradient requires an **adjoint structural solve**. Thus, the stress-constrained problems introduce both greater optimization nonlinearity and additional analysis cost.

### Four benchmark optimization problems

The authors construct four major optimization formulations.

For **mass-constrained compliance minimization**, compliance is minimized subject to a material constraint corresponding to a **40% volume fraction**.

For **stress-constrained mass minimization**, structural mass is minimized while satisfying the aggregated stress constraint. The allowable design stress is set to **110% of the maximum stress of the fully filled domain**, and the KS aggregation parameter is set to 100.

For **mass- and stress-constrained compliance minimization**, both volume and stress constraints are imposed. In 2D, the design stress is 110% of the maximum full-domain stress and the mass constraint corresponds to 40% volume. For 3D, these values are relaxed to **150% of the full-domain maximum stress and 60% volume** to reduce the number of infeasible benchmark cases.

Finally, for **mass- and frequency-constrained compliance minimization**, the target natural frequency is set to **1.2 times the frequency obtained from the optimized baseline mass-constrained compliance problem**.

### Benchmark domains and problem size

A particularly useful contribution of the paper is the diversity of its benchmark geometries. Four fundamental structural domains are considered:

- cantilever beam,
    
- Michell beam,
    
- MBB beam,
    
- L-bracket.
    

Each has both two- and three-dimensional variants, with additional versions containing circular or cylindrical cutouts. Multiple aspect ratios and three mesh refinement levels are also considered. Both structured and unstructured meshes are included.

The **figures on pages 6 and 7** make the breadth of this benchmark particularly clear. Page 6 shows the 2D quadrilateral meshes, including the conventional domains and corresponding domains containing cutouts, while page 7 shows their 3D hexahedral counterparts. Loads and constraints are distributed rather than applied at isolated nodes in order to reduce artificial stress concentrations.

The resulting 2D models contain approximately **3,120–55,340 degrees of freedom**, while the 3D problems contain approximately **32,174–355,533 degrees of freedom**.

### Linear-system solution

The computational infrastructure also reflects the changing cost of topology optimization as problem size increases.

For smaller 2D problems, the structural equations are solved using **direct sparse factorization with SuperLU**. Larger problems instead use **algebraic multigrid through PyAMG**. Frequency-constrained problems employ the Lanczos eigensolver available through ARPACK.

This is an important computational aspect of the paper: even though the central objective is benchmarking optimizers, the authors explicitly recognize that the structural linear system dominates computational expense. Consequently, scalable topology optimization depends not only on choosing an optimizer but also on employing scalable linear algebra.

### Optimizers investigated

Three optimizer families are considered: **SNOPT, IPOPT, and ParOpt**.

SNOPT is a working-set **sequential quadratic programming (SQP)** method employing line-search globalization. Its quadratic subproblems are solved using an active-set method capable of warm-starting from previous iterations. The authors evaluate both default SNOPT settings and a set of topology-optimization-specific tuned parameters.

IPOPT is an **interior-point algorithm** that solves a sequence of barrier problems and uses a filter line search for globalization, together with a feasibility restoration phase when necessary. In this study, IPOPT uses **MUMPS as its linear solver with METIS ordering**.

The tuned IPOPT configuration is particularly noteworthy. It changes the barrier strategy from monotone to **adaptive**, increases limited-memory history from 6 to **25**, disables gradient-based NLP scaling, uses full primal multiplier steps, and recalculates the multipliers.

ParOpt is specifically designed for large-scale topology optimization. The study examines eight variants incorporating an interior-point capability, an $\ell_1$ SQP trust-region approach, filter SQP, adaptive penalty updates, second-order corrections, and modified quasi-Newton Hessian updates.

### Scale of the numerical study

The benchmark is substantial. Across all formulations, meshes, dimensions, and optimizer configurations, the authors conduct **7,056 optimization runs**: 4,752 two-dimensional runs and 2,304 three-dimensional runs.

The analysis and gradient calculations are implemented through **OpenMDAO**, which enables the same structural model to be used consistently with the different optimizers and also provides finite-difference verification of analytical derivatives.

### Differences in optimized topology

One important result is that different optimization algorithms do not necessarily produce identical topologies, even when solving nominally the same mathematical problem.

The figures on pages 9–11 demonstrate this visually. For the 2D Michell beam, ParOpt and SNOPT produce well-defined but different structural layouts, whereas the IPOPT result contains considerable intermediate-density material. For the frequency-constrained L-bracket, however, all three optimizers produce similar, well-defined layouts.

The same tendency appears in three dimensions. For the 3D L-bracket, ParOpt and SNOPT converge to essentially the same topology while IPOPT contains substantial intermediate material. In the stress-constrained 3D cantilever problem, all three produce similar global layouts, although IPOPT again exhibits more intermediate-density material.

### Performance profiles and discreteness

Rather than selecting a few representative cases, the authors use **performance profiles** to evaluate optimizer behavior statistically across the benchmark set.

Two metrics are considered: objective value and **design discreteness**. To prevent infeasible solutions from appearing artificially attractive because of their objective values, only designs with constraint violations below $10^{-4}$ are included in the objective comparison.

The discreteness metric quantifies the amount of intermediate-density material. It is zero only for a completely binary 0–1 design. The sequence shown in **Figure 11 on page 12** visually demonstrates how increasing discreteness corresponds to progressively larger regions of intermediate density.

This distinction is important because two optimizers can obtain similar objective values while producing very different levels of convergence toward a discrete structural topology.

### Compliance-minimization results

For mass-constrained compliance minimization, the **modified quasi-Newton Hessian update in ParOpt has a major effect**. Nearly all runs using the Hessian correction obtain objective values within 1.2 times the best solution, while the corresponding ParOpt variants without the correction do so for only approximately 80% of cases.

The correction also strongly improves discreteness, with nearly all corrected ParOpt cases approaching near-zero intermediate density. Tuned SNOPT also performs strongly on this problem class.

### Stress-constrained results

Adding stress constraints changes optimizer behavior considerably.

For mass- and stress-constrained compliance minimization, ParOpt without Hessian information experiences significant convergence difficulties. The Hessian correction dramatically improves its behavior. SNOPT performs strongly across this problem set and generally obtains near-zero discreteness. The paper reports that IPOPT encounters substantial convergence problems, with only about **20% of the tested cases exhibiting desirable discreteness**.

The stress-constrained mass-minimization problem is even more challenging. In the authors' tests, tuned SNOPT obtains the best objective in nearly **70% of cases**, while selected ParOpt configurations are also competitive. IPOPT does not converge well for this formulation under the settings investigated.

### Frequency-constrained results

Interestingly, IPOPT behaves much better for the frequency-constrained problems.

Because solving the additional eigenvalue problem is computationally expensive, only the 2D cases are considered, giving **1,296 frequency-constrained optimization runs**. With the tuned settings, IPOPT produces near-best designs for approximately **80% of these cases**. ParOpt again benefits significantly from its Hessian correction.

This contrast is one of the paper's more interesting findings: **optimizer performance is strongly dependent on the mathematical structure of the topology optimization problem**.

### Overall conclusions

Across the benchmark examined in the paper, the authors report that **SNOPT showed the strongest overall robustness and performance**, generally producing low objective values and designs with near-zero discreteness. They also note an important qualification: SNOPT required the greatest computational time among the optimizers tested, although runtime was not the primary comparison metric.

ParOpt performs well across many of the problems, but its behavior is strongly improved by incorporating the modified quasi-Newton Hessian update. Adaptive penalty updates and second-order corrections provide benefits for certain problem classes, although their effect is more limited.

IPOPT exhibits a much more problem-dependent response. It performs particularly well for the highly nonlinear frequency-constrained problems but encounters convergence difficulties in several of the compliance- and stress-based formulations investigated. The authors explicitly note that additional parameter tuning could potentially improve IPOPT's performance.

The broader conclusion of the paper is therefore that **there is no universally effective optimizer configuration for topology optimization**. Different constraint types fundamentally alter the nonlinear optimization problem, and optimizer tuning can materially affect both objective convergence and the emergence of a discrete topology. The authors consequently emphasize the value of broad benchmark sets rather than drawing conclusions from a single canonical compliance-minimization problem.