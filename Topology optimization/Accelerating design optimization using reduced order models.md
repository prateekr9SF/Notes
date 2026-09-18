
**Youngsoo Choi, Geoffrey Oxberry, Daniel White, and Trenton Kirchdoerfer (2019)**  
Lawrence Livermore National Laboratory.

This paper is particularly relevant to your CalTop work because it addresses the same computational bottleneck you have been observing: **repeated large-scale linear solves inside density-based topology optimization**. Rather than replacing the finite-element model permanently with a reduced-order model (ROM), the authors develop a hybrid strategy that changes how accurately the structural and sensitivity systems are solved depending on the optimization's proximity to a KKT point.

## Density-Based Topology Optimization

The authors formulate structural topology optimization using element-wise volume fractions

μ∈RNd,0≤μi≤1,\boldsymbol{\mu}\in\mathbb{R}^{N_d}, \qquad 0\leq \mu_i\leq1,

where NdN_d is the number of design elements. Their general optimization problem contains an objective ff, a volume constraint, potentially several nonlinear constraints, and the discretized structural equilibrium equation

r(w;μ)=K(μ)w−b(μ)=0.\mathbf r(\mathbf w;\boldsymbol{\mu}) = \mathbf K(\boldsymbol{\mu})\mathbf w - \mathbf b(\boldsymbol{\mu}) = \mathbf 0.

Thus, as in a conventional density-based implementation, changing the density field modifies the stiffness matrix and requires the structural state to be recomputed.

The paper uses SIMP to drive the design toward solid-void solutions. Young's modulus is interpolated as

E(ρi)=ρisE0,E(\rho_i)=\rho_i^sE_0,

where s>1s>1 is the SIMP penalization exponent. For stress-constrained problems, a separate stress relaxation is introduced,

T(ρi)=ρiqT0,0<q<1,T(\rho_i)=\rho_i^qT_0, \qquad 0<q<1,

to address the stress singularity problem.

The authors also employ density filtering. They consider both a mass-matrix filter and the Helmholtz PDE filter

−r2∇2ρ+ρ=μ,-r^2\nabla^2\rho+\rho=\mu,

where rr controls the minimum length scale. The paper notes that filtering suppresses checkerboards and mesh dependence but introduces gray transition regions between solid and void.

## Why the Linear Solver Is the Bottleneck

The central computational observation is that topology optimization requires a **sequence** of related linear systems,

Akuk=bk.\mathbf A_k\mathbf u_k=\mathbf b_k.

These systems arise from the structural PDE solve and from sensitivity calculations. Although the matrices are sparse, their size and the number of repeated solves make this stage the dominant computational expense.

The paper gives a concrete example from its wind-turbine optimization. The complete optimization requires **2.1 hours**, of which **1.7 hours—about 81%—is spent solving linear systems**. Their ROM strategy reduces this linear-solve time to **0.48 hours**.

This is closely analogous to the issue you see when the structural solve and stress-adjoint solve dominate an optimization iteration: accelerating the optimization largely becomes a problem of accelerating a **sequence of slowly changing linear systems**.

## Adjoint Sensitivity Analysis

The paper explicitly contrasts direct and adjoint sensitivity methods. Starting with

dfdμ=∂f∂μ+∂f∂wdwdμ,\frac{df}{d\boldsymbol{\mu}} = \frac{\partial f}{\partial\boldsymbol{\mu}} + \frac{\partial f}{\partial\mathbf w} \frac{d\mathbf w}{d\boldsymbol{\mu}},

differentiation of structural equilibrium gives

0=∂r∂μ+∂r∂wdwdμ.0= \frac{\partial\mathbf r}{\partial\boldsymbol{\mu}} + \frac{\partial\mathbf r}{\partial\mathbf w} \frac{d\mathbf w}{d\boldsymbol{\mu}}.

The direct method would require approximately NdN_d solves—one for every design variable. By contrast, the adjoint method solves

(∂r∂w)Tλ=∂f∂w,\left( \frac{\partial\mathbf r}{\partial\mathbf w} \right)^T \boldsymbol{\lambda} = \frac{\partial f}{\partial\mathbf w},

and evaluates

dfdμ=∂f∂μ−λT∂r∂μ.\frac{df}{d\boldsymbol{\mu}} = \frac{\partial f}{\partial\boldsymbol{\mu}} - \boldsymbol{\lambda}^T \frac{\partial\mathbf r}{\partial\boldsymbol{\mu}}.

The authors therefore emphasize that adjoints are preferable for density topology optimization because NdN_d is normally far larger than the number of objectives and constraints.

This makes their acceleration method applicable not only to the primal structural solve but also to the **adjoint linear systems**.

## Core Idea of the Paper

The key idea is surprisingly simple:

> **Do not solve every linear system to high accuracy throughout the entire optimization.**

Early in optimization, the design changes substantially between iterations. Therefore, obtaining an extremely accurate structural solution for a design that will immediately change significantly is computationally wasteful.

Near convergence, however, accurate state and sensitivity solutions become increasingly important.

The authors therefore divide the optimization conceptually into two regimes. Far from the optimum, they permit an **inexact ROM solution**. Near the optimum, they switch to an accurate Krylov solution but accelerate it using information contained in the ROM basis.

The overall concept is shown particularly clearly in **Figure 1 on page 4**. The classical workflow performs a full physics PDE solve followed by full sensitivity analysis every optimization iteration. Their ROM workflow replaces these expensive operations with either a projection ROM or a ROM-recycling iterative solve.

Conceptually,

far from optimum→cheap/inexact ROM solve\boxed{ \text{far from optimum} \rightarrow \text{cheap/inexact ROM solve} }

while

near optimum→accurate ROM-recycled Krylov solve.\boxed{ \text{near optimum} \rightarrow \text{accurate ROM-recycled Krylov solve}. }

## How They Decide Whether an Accurate Solve Is Necessary

A particularly interesting feature is that the switching criterion is tied to the **KKT residual**, rather than simply optimization iteration number.

Because they use IPOPT, the authors define a KKT norm containing stationarity, primal feasibility, and complementarity errors. A large rKKTr_{\mathrm{KKT}} indicates that the current design is far from an optimum, while a small value indicates that the optimization is approaching a KKT point.

This is important because it creates an **optimization-aware linear solver tolerance**:

linear-solver accuracy⟷optimization convergence.\text{linear-solver accuracy} \longleftrightarrow \text{optimization convergence}.

The linear solver is therefore not treated as an isolated numerical operation with a fixed tolerance.

## Construction of the Reduced Basis

Topology optimization naturally produces a sequence of structural solutions,

u1,u2,…,uk.\mathbf u_1,\mathbf u_2,\ldots,\mathbf u_k.

As convergence is approached,

∥uk+1−uk∥2\|\mathbf u_{k+1}-\mathbf u_k\|_2

becomes small. Consequently, the new solution can often be approximated using a low-dimensional subspace formed from previous solutions.

The authors consider both **incremental QR** and **incremental SVD/POD** approaches. POD is attractive because it provides an optimally compressed representation of the previous solution snapshots in a least-squares sense.

Instead of recomputing an SVD of the entire snapshot matrix after every solve, they use an **incremental SVD**. This is crucial for HPC because performing a complete SVD repeatedly would itself become expensive. Their incremental formulation reduces the expensive update to an SVD of a small matrix whose dimension is associated with the reduced basis rank rather than the full finite-element problem.

They limit the reduced basis to

rmax⁡=10r_{\max}=10

in the reported topology-optimization examples.

That is a striking point: hundreds of thousands of design variables do **not** imply that hundreds of thousands of ROM modes are needed. The sequence of structural solutions encountered during optimization can occupy a very low-dimensional subspace.

## Projection-Based ROM

The full solution is approximated as

uk≈u~k=ukref+Φku^k,\mathbf u_k \approx \tilde{\mathbf u}_k = \mathbf u_k^{\mathrm{ref}} + \mathbf\Phi_k\hat{\mathbf u}_k,

where

Φk∈RNs×rk\mathbf\Phi_k\in\mathbb R^{N_s\times r_k}

contains the reduced basis vectors.

Galerkin projection gives the reduced system

A^ku^k=r^k,\hat{\mathbf A}_k\hat{\mathbf u}_k = \hat{\mathbf r}_k,

with

A^k=ΦkTAkΦk.\hat{\mathbf A}_k = \mathbf\Phi_k^T \mathbf A_k \mathbf\Phi_k.

Instead of solving an Ns×NsN_s\times N_s system, one therefore solves an rk×rkr_k\times r_k problem.

But the authors **do not blindly trust the ROM**. They calculate its relative residual,

rROM=∥bk−Aku~k∥∥bk∥,r_{\mathrm{ROM}} = \frac{ \|\mathbf b_k-\mathbf A_k\tilde{\mathbf u}_k\| }{ \|\mathbf b_k\| },

and require

rROM<ϵROM,r_{\mathrm{ROM}}<\epsilon_{\mathrm{ROM}},

where

ϵROM=κROMrKKT.\epsilon_{\mathrm{ROM}} = \kappa_{\mathrm{ROM}}r_{\mathrm{KKT}}.

Thus, when rKKTr_{\mathrm{KKT}} is large, the ROM can be relatively inaccurate. As IPOPT approaches convergence and rKKTr_{\mathrm{KKT}} decreases, the allowable ROM error automatically becomes smaller.

## ROM-Recycling PCG

If the ROM solution does not satisfy the required accuracy, the authors **do not discard it and start CG from zero**.

Instead, they use the reduced basis to augment the Krylov space.

Their baseline linear solver is

PCG + HYPRE AMG\boxed{\text{PCG + HYPRE AMG}}

for the structural systems, which are assumed to be sparse, symmetric, and positive definite. The AMG preconditioner is provided by **HYPRE**.

Ordinary PCG searches over the Krylov space

Kj.\mathcal K_j.

Their recycled PCG instead searches over

Gk+Kj\boxed{ \mathcal G_k+\mathcal K_j }

where

Gk=range⁡(Φk).\mathcal G_k=\operatorname{range}(\mathbf\Phi_k).

Thus the ROM contains important directions learned from previous topology iterations, while CG only needs to calculate the components that the ROM cannot already represent.

Even better, the initial guess for PCG is the ROM solution itself,

uk(0)=u~k.\mathbf u_k^{(0)} = \tilde{\mathbf u}_k.

The authors show that this is an optimal starting point within the reduced subspace in the energy norm.

So their solve sequence is essentially

ROM prediction→check residual→{accept ROM,ROM-recycled PCG + AMG.\boxed{ \text{ROM prediction} \rightarrow \text{check residual} \rightarrow \begin{cases} \text{accept ROM},\\ \text{ROM-recycled PCG + AMG}. \end{cases} }

## Inexact PCG Tolerances

The same KKT idea is applied to the PCG tolerance.

One formulation proposed in the paper is

ϵPCG=min⁡[max⁡(κPCGrKKT,ϵPCGlower),ϵPCGupper].\epsilon_{\mathrm{PCG}} = \min \left[ \max \left( \kappa_{\mathrm{PCG}}r_{\mathrm{KKT}}, \epsilon_{\mathrm{PCG}}^{\mathrm{lower}} \right), \epsilon_{\mathrm{PCG}}^{\mathrm{upper}} \right].

The authors also propose a cutoff formulation in which relatively loose tolerances are permitted while

rKKT>κcut,r_{\mathrm{KKT}}>\kappa_{\mathrm{cut}},

and the prescribed accurate tolerance is enforced once

rKKT≤κcut.r_{\mathrm{KKT}}\leq\kappa_{\mathrm{cut}}.

The central principle is again that the required accuracy of the linear solve increases as optimization convergence is approached.

## CPU/HPC Implementation

This is explicitly an HPC implementation rather than a small MATLAB demonstration. The authors state that their method is implemented as a **fully parallel C++ production code developed at LLNL**.

Their computational stack is essentially

IPOPT+parallel C++ topology optimization+PCG+HYPRE AMG+libROM\boxed{ \text{IPOPT} + \text{parallel C++ topology optimization} + \text{PCG} + \text{HYPRE AMG} + \text{libROM} }

with incremental QR/SVD implemented through **libROM**. The calculations are run on LLNL's Quartz cluster.

This makes the comparisons particularly meaningful because the ROM method is compared against an already parallel iterative baseline rather than against an inefficient serial solver.

## 3D Cantilever Results

The first compliance example is a 3D cantilever with

3,000,24,000,192,0003{,}000,\quad24{,}000,\quad192{,}000

design variables. They use s=3s=3, a Helmholtz filter, IPOPT with a 10−610^{-6} convergence tolerance, rmax⁡=10r_{\max}=10, and **36 processors**.

For the largest, **192,000-design-variable** problem, the default method requires

32293229

total linear iterations, while incremental QR requires

942942

and incremental SVD requires

989.989.

Linear-solve wall time drops from

761.8 s761.8\ {\rm s}

to

267.5 s267.5\ {\rm s}

with QR and

238.3 s238.3\ {\rm s}

with SVD, corresponding to speedups of **2.8× and 3.2×**, respectively. Importantly, all three approaches produce the same reported optimal compliance of **13.6**.

## Wind-Turbine Blade: The Most Interesting HPC Result

The wind-turbine blade is considerably more relevant to large-scale aerospace structures.

The model contains

414,979 design variables\boxed{414{,}979\text{ design variables}}

and uses an **unstructured first-order tetrahedral mesh**, two load cases, SIMP with s=3s=3, IPOPT, and **72 processors**.

This case exposes a weakness of AMG alone. The baseline

PCG + HYPRE AMG\text{PCG + HYPRE AMG}

requires an average of

265.5265.5

iterations per linear solve.

Adding ROM recycling reduces this to

25.825.8

with incremental QR and

27.327.3

with incremental SVD—roughly a **factor of ten reduction in Krylov iterations**.

The full numbers are especially compelling:

|Method|Avg. Krylov iterations|Total linear iterations|Linear-solve time|
|---|--:|--:|--:|
|PCG + AMG|265.5|372,196|1.70 h|
|ROM + QR|25.8|56,542|0.55 h|
|ROM + SVD|27.3|51,062|0.48 h|

The resulting linear-solve speedups are **3.1× and 3.5×**, despite both ROM approaches actually requiring _more IPOPT iterations_ than the baseline. All methods converge to the same reported compliance, 2.612.61, with KKT norms below 10−610^{-6}.

This result demonstrates that reducing Krylov iterations can matter much more than reducing optimization iterations.

## Stress-Constrained Topology Optimization

The paper also demonstrates that the approach is not restricted to compliance.

For the L-bracket example, the authors solve

minimum mass subject to a stress constraint\boxed{\text{minimum mass subject to a stress constraint}}

with **102,400 design variables**. Von Mises stress is aggregated using a **pp-norm with p=8p=8**. The stress relaxation exponent is

q=0.5,q=0.5,

while the stiffness SIMP exponent remains

s=3.s=3.

They use a Helmholtz filter and IPOPT and run the calculations using **144 processors**.

This is especially relevant to your current stress-constrained formulation because the ROM approach must accelerate both the structural state and the additional sensitivity/adjoint calculations associated with the stress constraint.

For this problem, the baseline AMG preconditioner already performs reasonably well because the mesh is structured. Nevertheless, ROM recycling reduces the average iterations from

61.061.0

to

39.539.5

for QR and

46.546.5

for SVD.

The total linear-solve time decreases from

1.5 h1.5\ {\rm h}

to approximately

0.7 h,0.7\ {\rm h},

giving approximately a **2.1× speedup**. All approaches produce the same optimal mass of **0.38** and converge to KKT norms below 10−610^{-6}.

## What the Paper Says About AMG

An important nuance is that the authors are **not proposing ROM recycling as a replacement for a good preconditioner**.

They explicitly state that preconditioning remains essential and mention Jacobi, incomplete Cholesky, Schur-complement approaches, and multigrid methods. Their ROM approach is instead layered on top of an existing preconditioner.

Their experiments demonstrate the distinction:

AMG improves each individual system\boxed{ \text{AMG improves each individual system} }

whereas

ROM recycling exploits information across optimization iterations.\boxed{ \text{ROM recycling exploits information across optimization iterations}. }

The latter becomes particularly valuable when AMG alone struggles, as seen with the unstructured tetrahedral wind-turbine mesh.

## Connection to PARDISO-Based CalTop

For your current CalTop implementation, there is an important distinction.

Your present approach using PARDISO is approximately

Kkuk\mathbf K_k \overset{\text{factorize}}{\longrightarrow} \mathbf u_k

at each optimization iteration. Because topology optimization changes ρ\rho,

Kk+1≠Kk,\mathbf K_{k+1}\neq\mathbf K_k,

so repeated numerical factorization becomes expensive.

Choi et al. instead exploit the fact that, although the **matrix changes**, the resulting solution vectors often evolve smoothly:

uk+1≈span⁡{uk,uk−1,…}.\mathbf u_{k+1}\approx \operatorname{span} \{ \mathbf u_k, \mathbf u_{k-1},\ldots \}.

Their approach therefore suggests a fundamentally different route for CalTop:

PARDISO direct⟶PCG + AMG + solution recycling.\boxed{ \text{PARDISO direct} \quad\longrightarrow\quad \text{PCG + AMG + solution recycling}. }

For a linear-elastic problem with a symmetric positive-definite stiffness matrix, the paper's PCG formulation is directly applicable in principle. For systems that become indefinite or nonsymmetric, the authors explicitly note that the same recycling concept can instead be combined with methods such as MINRES, GCROT, or GMRES.

## Particularly Relevant to Your Stress Adjoint

There is another useful consequence for your current workflow.

If your elastic equilibrium is

KU=F\mathbf K\mathbf U=\mathbf F

and your stress sensitivity requires

KTλσ=bσ,\mathbf K^T\boldsymbol{\lambda}_\sigma = \mathbf b_\sigma,

then for linear elasticity,

KT=K.\mathbf K^T=\mathbf K.

The primal and stress-adjoint problems therefore share the same operator but have different right-hand sides. Choi et al.'s broader idea—retaining useful solution subspaces across related linear systems—is consequently attractive for both the sequence across topology iterations and the multiple state/adjoint systems within an iteration. The paper itself frames its acceleration around the repeated PDE and sensitivity linear systems generated by optimization.

## Main Limitation

The authors are careful not to claim a complete convergence theory. Their choices governing allowable ROM and iterative-solver inexactness are partly heuristic. They specifically identify the need for theoretical analysis of how ROM-induced PDE-solve inexactness affects interior-point convergence.

They also note that constructing the reduced operator

ΦTAΦ\mathbf\Phi^T\mathbf A\mathbf\Phi

can itself become expensive. Hyper-reduction could address this cost, but it is **not implemented in the numerical experiments in this paper**.

## Main Takeaway for Large-Scale CPU Topology Optimization

The paper's computational philosophy can be summarized as

Do not treat every topology iteration as an unrelated linear system.\boxed{ \text{Do not treat every topology iteration as an unrelated linear system.} }

Conventional:

ρk→Kk→accurate solve→ρk+1→Kk+1→accurate solve→⋯\rho_k \rightarrow \mathbf K_k \rightarrow \text{accurate solve} \rightarrow \rho_{k+1} \rightarrow \mathbf K_{k+1} \rightarrow \text{accurate solve} \rightarrow\cdots

Choi et al.:

previous solutions→incremental QR/SVD→Φk→ROM prediction→KKT-dependent accuracy check→ROM-recycled PCG + HYPRE AMG if needed.\boxed{ \begin{aligned} \text{previous solutions} &\rightarrow \text{incremental QR/SVD}\\ &\rightarrow \mathbf\Phi_k\\ &\rightarrow \text{ROM prediction}\\ &\rightarrow \text{KKT-dependent accuracy check}\\ &\rightarrow \text{ROM-recycled PCG + HYPRE AMG if needed}. \end{aligned}}

The most compelling result for large-scale density-based TO is the **414,979-variable unstructured tetrahedral blade problem**, where HYPRE-AMG-preconditioned PCG alone requires an average of **265.5 Krylov iterations**, while ROM recycling reduces this to roughly **26–27 iterations** and reduces linear-solve time from **1.70 h to 0.48–0.55 h** without changing the reported optimal compliance.

For CalTop, this paper therefore provides a strong literature basis for investigating **PETSc/HYPRE iterative solvers plus Krylov/reduced-basis recycling as an alternative to repeated PARDISO factorizations**, particularly as the number of structural DOFs grows and when both primal and stress-adjoint solves must be performed during every design evaluation.