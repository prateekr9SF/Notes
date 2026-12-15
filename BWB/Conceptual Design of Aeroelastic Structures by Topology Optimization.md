---
title: Conceptual Design of Aeroelastic Structures by Topology Optimization
authors:
  - Kurt Maute
  - Michael Allen
year: 2004
journal: Structural and Multidisciplinary Optimization
volume: 27
pages: 27-42
doi: 10.1007/s00158-003-0362-z
tags:
  - Aeroelasticity
  - AeroelasticTailoring
  - TopologyOptimization
  - SIMP
  - FluidStructureInteraction
  - DiscreteAdjoint
  - CoupledAdjoint
  - StructuralOptimization
  - HighFidelityMDO
  - EulerCFD
  - SequentialAugmentedLagrangian
---

# Maute and Allen (2004) – Conceptual Design of Aeroelastic Structures by Topology Optimization

**DOI:** https://doi.org/10.1007/s00158-003-0362-z

## TL;DR

> [!abstract] Summary
> This paper presents a high-fidelity aeroelastic topology optimization framework for determining the optimal internal structural layout of flexible aircraft wings while explicitly accounting for fluid-structure interaction. The methodology combines SIMP-based material topology optimization, three-dimensional structural finite element analysis, nonlinear Euler CFD, and a three-field formulation coupling structural displacements, aerodynamic flow variables, and fluid mesh deformation. Analytical coupled adjoint sensitivities enable gradient-based optimization involving thousands of structural design variables. A Sequential Augmented Lagrangian method combined with a limited-memory quasi-Newton algorithm solves the resulting optimization problem. Two numerical examples demonstrate that neglecting the dependence of aerodynamic loads on structural deformation can produce aerodynamically inferior structural layouts. In the first example, the drag of a structure optimized under constant aerodynamic pressure is more than twice that of the aeroelastically optimized structure. In the second example, topology optimization reduces the internal structural mass of a three-dimensional rib-spar wing by approximately 49.2% while improving its lift-to-drag ratio by approximately 5%.

## Research Motivation

Conventional aircraft structural design frequently separates aerodynamic and structural optimization.

A typical sequential design procedure consists of:

1. Optimizing the aerodynamic shape under the assumption of a rigid structure.
2. Designing the internal structural layout to reproduce the aerodynamically optimal shape under loading.

This procedure is commonly referred to as the jig-shape approach.

The authors identify several limitations:

- The aerodynamically optimal shape may not be achievable with a feasible structural layout.
- The structural mass required to reproduce the aerodynamic shape may alter aircraft lift requirements.
- Changes in structural stiffness modify aerodynamic loading through elastic deformation.
- Aerodynamic and structural design objectives are strongly coupled.
- Sequential optimization does not necessarily produce a multidisciplinary optimum.
- Conventional structural sizing optimization requires a predefined arrangement of spars, ribs, and stiffeners.
- Existing high-fidelity aeroelastic optimization studies typically considered fewer than 50 design variables.
- Conceptual structural layout optimization requires substantially greater design freedom.

The central objective is to develop a methodology capable of generating an internal structural layout that produces a favorable deformed aerodynamic shape while satisfying structural and aerodynamic design constraints.

> [!important] Central Research Question
> How should structural material be distributed inside a flexible wing when the aerodynamic loads themselves depend on the structural material distribution and resulting elastic deformation?

## Main Contributions

- Extension of density-based material topology optimization to strongly coupled fluid-structure interaction problems.
- High-fidelity three-dimensional aeroelastic analysis using nonlinear Euler CFD and structural finite elements.
- Explicit treatment of fluid mesh deformation as an independent physical field.
- Analytical coupled adjoint sensitivity analysis for thousands of structural design variables.
- Development of a staggered solution procedure for the coupled adjoint equations.
- Application of a Sequential Augmented Lagrangian optimization algorithm to large-scale aeroelastic topology optimization.
- Simultaneous consideration of aerodynamic lift, drag, structural mass, displacement, and stress.
- Demonstration of the importance of deformation-dependent aerodynamic loading.
- Conceptual generation of structural reinforcement layouts without requiring a near-optimal initial structural design.
- Optimization of existing three-dimensional rib-spar structures.

## Numerical Methodology

| Component | Method |
|---|---|
| Structural analysis | Three-dimensional finite element method |
| Structural constitutive model | Linear elasticity |
| Structural elements | ANS plate and shell elements |
| Aerodynamic analysis | Three-dimensional nonlinear Euler equations |
| CFD discretization | Second-order finite volume method |
| Numerical flux | Roe approximate Riemann solver |
| Flow formulation | Arbitrary Lagrangian-Eulerian formulation |
| Fluid mesh deformation | Improved torsional spring analogy |
| Fluid-structure coupling | Three-field formulation |
| Interface transfer | Conservative load and displacement transfer |
| Primal solution | Staggered quasi-Newton/block Gauss-Seidel |
| Sensitivity analysis | Coupled analytical discrete adjoint |
| Adjoint solution | Staggered iterative procedure |
| Topology parameterization | Density-based SIMP |
| Regularization | Modified sensitivity filtering and continuation |
| Optimization algorithm | Sequential Augmented Lagrangian |
| Inner optimization | Limited-memory bound-constrained quasi-Newton |
| Structural design variables | Elemental relative densities |
| Maximum demonstrated design dimension | 6,464 variables |

## Conceptual Aeroelastic Topology Optimization

Figure 1 on page 28 illustrates the proposed conceptual design methodology.

The initial configuration consists of:

- A prescribed undeformed aerodynamic surface.
- An internal structural design domain.
- Prescribed structural boundary conditions.
- Optional regions excluded from material optimization.

The optimizer determines the distribution of material within the structural design domain.

The resulting material distribution determines the structural stiffness.

The structural stiffness determines the aeroelastic deformation.

The aeroelastic deformation modifies the aerodynamic surface and therefore the aerodynamic loads.

This establishes the coupled design dependency:

$$
\boldsymbol{\rho}
\rightarrow
\mathbf{K}
\rightarrow
\mathbf{u}
\rightarrow
\mathbf{x}
\rightarrow
\mathbf{w}
\rightarrow
\mathbf{f}^{a}
\rightarrow
\mathbf{u}
$$

where:

- $\boldsymbol{\rho}$ is the structural density distribution.
- $\mathbf{K}$ is the structural stiffness matrix.
- $\mathbf{u}$ is the structural displacement vector.
- $\mathbf{x}$ is the fluid mesh displacement vector.
- $\mathbf{w}$ is the aerodynamic state vector.
- $\mathbf{f}^{a}$ is the aerodynamic force vector.

> [!important] Design Philosophy
> The aerodynamic surface topology is preserved, but its loaded geometry is allowed to change through structural deformation. The optimizer therefore controls the deformed aerodynamic shape indirectly through the internal structural material distribution.

The methodology does not simultaneously optimize the undeformed aerodynamic surface using independent aerodynamic shape design variables.

## Material Topology Optimization

### Material Indicator Function

The structural geometry is initially described using a binary material indicator function:

$$
\chi(\mathbf{x})=
\begin{cases}
1, & \mathbf{x}\in\Omega_m\\
0, & \mathbf{x}\in\Omega_d\setminus\Omega_m
\end{cases}
$$

where:

- $\Omega_d$ is the structural design domain.
- $\Omega_m$ is the material domain.
- $\chi=1$ represents solid material.
- $\chi=0$ represents void.

The objective of topology optimization is to determine the optimal material domain:

$$
\Omega_m^*\subseteq\Omega_d
$$

Direct optimization of the binary indicator function produces a difficult integer optimization problem.

The problem is therefore relaxed by introducing a continuous material density.

### SIMP Material Interpolation

The authors employ the Solid Isotropic Material with Penalization approach.

Define the relative density:

$$
s_e=\frac{\rho_e}{\rho_0}
$$

where:

- $\rho_e$ is the material density of element $e$.
- $\rho_0$ is the density of the bulk material.

The Young's modulus is interpolated as:

$$
\boxed{
E_e=E_0s_e^\beta
}
$$

where:

- $E_0$ is the Young's modulus of the bulk material.
- $\beta$ is the SIMP penalization exponent.

The authors consider:

$$
\beta\geq3
$$

The corresponding element stiffness matrix can be expressed as:

$$
\mathbf{K}_e(s_e)
=
s_e^\beta\mathbf{K}_e^0
$$

assuming constant Poisson's ratio.

The global structural stiffness matrix is assembled from the elemental stiffness contributions:

$$
\mathbf{K}(\mathbf{s})
=
\sum_{e=1}^{n_e}
s_e^\beta\mathbf{K}_e^0
$$

with the appropriate finite element assembly operators implied.

### SIMP Penalization

The nonlinear stiffness interpolation penalizes intermediate material densities.

For example, for:

$$
\beta=3
$$

and:

$$
s_e=0.5
$$

the relative stiffness becomes:

$$
\frac{E_e}{E_0}
=
0.5^3
=
0.125
$$

The element retains 50% of its bulk material mass but only 12.5% of its bulk stiffness.

Consequently, intermediate-density material is generally inefficient for conventional stiffness-driven structural design.

The material interpolation encourages the formation of approximately solid and void regions.

### Structural Mass

The structural mass within the design domain is:

$$
m(\mathbf{s})
=
\rho_0
\sum_{e=1}^{n_e}
s_eV_e
$$

where $V_e$ is the volume of element $e$.

The mass sensitivity is:

$$
\frac{\partial m}{\partial s_e}
=
\rho_0V_e
$$

For grouped elemental design variables, the corresponding element volumes are summed.

### Structural Stiffness Sensitivity

Differentiating the SIMP interpolation gives:

$$
\boxed{
\frac{\partial\mathbf{K}_e}{\partial s_e}
=
\beta s_e^{\beta-1}
\mathbf{K}_e^0
}
$$

This derivative constitutes a principal contribution to the coupled aeroelastic design sensitivity.

## Topology Optimization Regularization

The authors discuss several numerical difficulties associated with density-based topology optimization:

- Checkerboard patterns.
- Mesh dependency.
- Dependence on mesh orientation.
- Formation of arbitrarily small structural members.
- Intermediate-density material.
- Local minima.

The paper employs a modified sensitivity filtering approach based on the work of Sigmund.

A representative conventional sensitivity filter can be expressed as:

$$
\widehat{
\frac{\partial q}{\partial s_i}
}
=
\frac{
\sum_{j\in N_i}
H_{ij}s_j
\frac{\partial q}{\partial s_j}
}{
s_i\sum_{j\in N_i}H_{ij}
}
$$

where:

$$
H_{ij}
=
\max(0,r_{\min}-d_{ij})
$$

and:

- $N_i$ is the neighborhood of element $i$.
- $r_{\min}$ is the filter radius.
- $d_{ij}$ is the distance between elements.

The paper employs a modified version of this filtering concept to compensate for gradient smoothing errors and improve convergence of the Sequential Augmented Lagrangian iterations.

The filtering procedure is embedded within a continuation strategy intended to progressively reduce the fuzziness of the optimized material distribution.

> [!note] Regularization
> The authors do not simply apply conventional SIMP optimization without regularization. The filtering and continuation procedures are important for obtaining interpretable structural layouts and improving optimization convergence.

## Three-Field Aeroelastic Formulation

The aeroelastic governing equations are formulated using three independent state fields:

1. Structural displacement.
2. Fluid mesh displacement.
3. Aerodynamic flow variables.

The complete state vector is:

$$
\mathbf{y}
=
\begin{bmatrix}
\mathbf{u}\\
\mathbf{x}\\
\mathbf{w}
\end{bmatrix}
$$

The coupled aeroelastic residual is:

$$
\boxed{
\mathbf{G}
=
\begin{bmatrix}
\mathbf{S}(\mathbf{s},\mathbf{u},\mathbf{x},\mathbf{w})\\
\mathbf{D}(\mathbf{s},\mathbf{x},\mathbf{u})\\
\mathbf{F}(\mathbf{s},\mathbf{w},\mathbf{x})
\end{bmatrix}
=
\mathbf{0}
}
$$

where:

- $\mathbf{S}$ is the structural equilibrium residual.
- $\mathbf{D}$ is the fluid mesh deformation residual.
- $\mathbf{F}$ is the aerodynamic residual.

The explicit structural displacement dependence of the mesh residual represents the fluid-structure interface boundary condition.

This three-field formulation follows the framework introduced by Farhat et al. (1995).

> [!important] Three-Field Coupling
> Fluid mesh deformation is treated as a governing subsystem rather than merely a preprocessing operation. Its influence must therefore be included in the coupled sensitivity analysis.

## Fluid-Structure Interface Conditions

The aerodynamic and structural systems are coupled through two principal interface conditions.

### Dynamic Compatibility

The structural traction is determined by the aerodynamic pressure:

$$
\boldsymbol{\sigma}\mathbf{n}
=
-p_a(\mathbf{w},\mathbf{x})\mathbf{n}
\qquad
\text{on }\Gamma_{FS}
$$

where:

- $\boldsymbol{\sigma}$ is the structural stress tensor.
- $\mathbf{n}$ is the interface normal.
- $p_a$ is the aerodynamic pressure.
- $\Gamma_{FS}$ is the fluid-structure interface.

The aerodynamic pressure depends on both the aerodynamic state and the deformed fluid mesh.

### Kinematic Compatibility

The displacement of the fluid mesh at the interface must match the structural surface displacement:

$$
\mathbf{x}_{\Gamma}
=
\mathbf{P}\mathbf{u}
$$

where $\mathbf{P}$ is the displacement transfer operator.

The structural and aerodynamic meshes are not required to be conforming.

The transfer operators account for the differences between the structural and aerodynamic discretizations.

## Conservative Fluid-Structure Transfer

Let the aerodynamic interface displacement be:

$$
\mathbf{x}_{\Gamma}
=
\mathbf{P}\mathbf{u}
$$

A virtual-work-consistent load transfer can be expressed as:

$$
\mathbf{f}^{a}
=
\mathbf{P}^{T}\mathbf{f}_{\Gamma}
$$

This follows from the virtual work relationship:

$$
\delta\mathbf{u}^{T}\mathbf{f}^{a}
=
\delta\mathbf{x}_{\Gamma}^{T}
\mathbf{f}_{\Gamma}
$$

Substituting the displacement transfer relation gives:

$$
\delta\mathbf{u}^{T}\mathbf{f}^{a}
=
\delta\mathbf{u}^{T}
\mathbf{P}^{T}
\mathbf{f}_{\Gamma}
$$

The resulting transpose relationship provides a consistent transfer of aerodynamic forces and structural displacements.

The authors employ conservative transfer algorithms developed by Farhat et al. (1998).

## Structural Governing Equations

The structural response is modeled using linear elastic finite elements.

The structural equilibrium residual is:

$$
\boxed{
\mathbf{S}
=
\mathbf{K}(\mathbf{s})\mathbf{u}
-
\mathbf{f}^{a}(\mathbf{x},\mathbf{w})
-
\mathbf{f}
=
\mathbf{0}
}
$$

where:

- $\mathbf{K}$ is the structural stiffness matrix.
- $\mathbf{u}$ is the structural displacement vector.
- $\mathbf{f}^{a}$ is the aerodynamic force vector.
- $\mathbf{f}$ represents additional structural loads.

Although the structural constitutive formulation is linear, the complete aeroelastic problem is nonlinear because aerodynamic loading depends on the deformed structural geometry.

### Structural Residual Derivatives

The partial derivative with respect to structural displacement is:

$$
\frac{\partial\mathbf{S}}{\partial\mathbf{u}}
=
\mathbf{K}
$$

The derivative with respect to the aerodynamic state is:

$$
\frac{\partial\mathbf{S}}{\partial\mathbf{w}}
=
-
\frac{\partial\mathbf{f}^{a}}{\partial\mathbf{w}}
$$

The derivative with respect to fluid mesh displacement is:

$$
\frac{\partial\mathbf{S}}{\partial\mathbf{x}}
=
-
\frac{\partial\mathbf{f}^{a}}{\partial\mathbf{x}}
$$

For design-independent additional loads, the explicit structural design derivative is:

$$
\boxed{
\frac{\partial\mathbf{S}}{\partial s_i}
=
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
}
$$

Additional terms are required if external forces, body forces, or transfer operators depend explicitly on the design variables.

## Aerodynamic Governing Equations

The aerodynamic flow is modeled using the three-dimensional compressible Euler equations.

The conservative aerodynamic state vector is:

$$
\mathbf{w}
=
\begin{bmatrix}
\rho_f\\
\rho_fu_f\\
\rho_fv_f\\
\rho_fw_f\\
\rho_fE_t
\end{bmatrix}
$$

where:

- $\rho_f$ is the fluid density.
- $u_f,v_f,w_f$ are the velocity components.
- $E_t$ is the total specific energy.

The governing conservation equations can be written as:

$$
\frac{\partial\mathbf{w}}{\partial t}
+
\nabla\cdot\mathbf{F}_c(\mathbf{w})
=
0
$$

The authors employ an Arbitrary Lagrangian-Eulerian formulation to accommodate fluid mesh motion.

In integral form, the ALE conservation equations can be represented as:

$$
\frac{d}{dt}
\int_{\Omega(t)}
\mathbf{w}\,d\Omega
+
\int_{\partial\Omega(t)}
\left[
\mathbf{F}_c
-
\mathbf{w}\mathbf{v}_g
\right]
\cdot\mathbf{n}\,d\Gamma
=
0
$$

where $\mathbf{v}_g$ is the grid velocity.

For the steady-state aeroelastic equilibrium considered in this paper:

$$
\boxed{
\mathbf{F}_2(\mathbf{x},\mathbf{w})
=
\mathbf{0}
}
$$

The subscript denotes the second-order spatial accuracy of the aerodynamic residual.

### CFD Numerical Discretization

The aerodynamic solver employs:

- Three-dimensional finite volume discretization.
- Roe approximate Riemann solver.
- Second-order spatial accuracy.
- Nonlinear compressible Euler flow.
- Deformed computational meshes.

The nonlinear Euler formulation allows the simulation to capture compressibility effects and shock waves.

This represents a substantial increase in aerodynamic fidelity compared with linear potential-flow or vortex lattice formulations.

However, viscous drag, boundary-layer development, turbulence, and viscous separation are not represented.

## Fluid Mesh Deformation

The computational fluid mesh is deformed using an improved torsional spring analogy.

The fluid mesh is treated as a fictitious elastic medium.

The fluid mesh displacement vector is partitioned into:

$$
\mathbf{x}
=
\begin{bmatrix}
\mathbf{x}_{\Omega_F}\\
\mathbf{x}_{\Gamma}
\end{bmatrix}
$$

where:

- $\mathbf{x}_{\Omega_F}$ contains interior fluid mesh displacements.
- $\mathbf{x}_{\Gamma}$ contains interface mesh displacements.

The mesh equilibrium equations can be expressed as:

$$
\mathbf{K}_{\Omega_F\Omega_F}
\mathbf{x}_{\Omega_F}
+
\mathbf{K}_{\Omega_F\Gamma}
\mathbf{x}_{\Gamma}
=
0
$$

The interface displacement condition is:

$$
\mathbf{x}_{\Gamma}
=
\mathbf{P}\mathbf{u}
$$

Substituting gives:

$$
\boxed{
\mathbf{K}_{\Omega_F\Omega_F}
\mathbf{x}_{\Omega_F}
+
\mathbf{K}_{\Omega_F\Gamma}
\mathbf{P}\mathbf{u}
=
0
}
$$

The interior mesh displacement is therefore:

$$
\mathbf{x}_{\Omega_F}
=
-
\mathbf{K}_{\Omega_F\Omega_F}^{-1}
\mathbf{K}_{\Omega_F\Gamma}
\mathbf{P}\mathbf{u}
$$

The mesh deformation residual consists of both interior equilibrium and interface compatibility:

$$
\mathbf{D}
=
\begin{bmatrix}
\mathbf{D}_{\Omega_F}\\
\mathbf{D}_{\Gamma}
\end{bmatrix}
$$

with:

$$
\mathbf{D}_{\Omega_F}
=
\mathbf{K}_{\Omega_F\Omega_F}
\mathbf{x}_{\Omega_F}
+
\mathbf{K}_{\Omega_F\Gamma}
\mathbf{P}\mathbf{u}
$$

and:

$$
\mathbf{D}_{\Gamma}
=
\mathbf{x}_{\Gamma}
-
\mathbf{P}\mathbf{u}
$$

## Complete Coupled Aeroelastic System

Combining the structural, mesh deformation, and aerodynamic equations gives:

$$
\boxed{
\begin{bmatrix}
\mathbf{K}\mathbf{u}
-
\mathbf{f}^{a}
-
\mathbf{f}\\
\mathbf{K}_{\Omega_F\Omega_F}
\mathbf{x}_{\Omega_F}
+
\mathbf{K}_{\Omega_F\Gamma}
\mathbf{P}\mathbf{u}\\
\mathbf{x}_{\Gamma}
-
\mathbf{P}\mathbf{u}\\
\mathbf{F}_2(\mathbf{x},\mathbf{w})
\end{bmatrix}
=
\mathbf{0}
}
$$

This is the central governing system underlying the aeroelastic topology optimization framework.

The individual governing equations possess different numerical properties:

- Structural equilibrium is linear for fixed aerodynamic loading.
- Mesh deformation is a fictitious elastic equilibrium problem.
- Aerodynamic equilibrium is nonlinear.
- The complete coupled aeroelastic system is nonlinear.

## Coupled Aeroelastic Jacobian

The coupled aeroelastic Jacobian is:

$$
\mathbf{A}
=
\frac{\partial\mathbf{G}}
{\partial\mathbf{y}}
$$

Using the three-field representation:

$$
\boxed{
\mathbf{A}
=
\begin{bmatrix}
\mathbf{S}_{\mathbf{u}}
&
\mathbf{S}_{\mathbf{x}}
&
\mathbf{S}_{\mathbf{w}}
\\
\mathbf{D}_{\mathbf{u}}
&
\mathbf{D}_{\mathbf{x}}
&
\mathbf{0}
\\
\mathbf{0}
&
\mathbf{F}_{\mathbf{x}}
&
\mathbf{F}_{\mathbf{w}}
\end{bmatrix}
}
$$

where the subscript notation denotes partial differentiation.

The off-diagonal blocks represent the physical coupling between the governing subsystems.

| Jacobian block | Physical interpretation |
|---|---|
| $\mathbf{S}_{\mathbf{u}}$ | Structural stiffness |
| $\mathbf{S}_{\mathbf{x}}$ | Influence of mesh geometry on aerodynamic loading |
| $\mathbf{S}_{\mathbf{w}}$ | Influence of aerodynamic state on structural loading |
| $\mathbf{D}_{\mathbf{u}}$ | Structural displacement transfer to fluid mesh |
| $\mathbf{D}_{\mathbf{x}}$ | Fluid mesh deformation stiffness |
| $\mathbf{F}_{\mathbf{x}}$ | Aerodynamic sensitivity to mesh geometry |
| $\mathbf{F}_{\mathbf{w}}$ | Aerodynamic residual Jacobian |

The structural stiffness matrix is symmetric.

The complete aeroelastic Jacobian is generally nonsymmetric.

> [!important] Coupled System
> Symmetry of the structural stiffness matrix does not imply symmetry of the coupled aeroelastic Jacobian. The off-diagonal aerodynamic and mesh coupling terms fundamentally change the mathematical structure of the sensitivity problem.

## Staggered Aeroelastic Solution Procedure

The authors employ a partitioned solution strategy rather than directly solving the complete monolithic nonlinear system.

The method combines:

- Quasi-Newton linearization.
- Approximate Jacobian construction.
- Block Gauss-Seidel iteration.
- Discipline-specific numerical solvers.

The general procedure is:

1. Initialize the structural displacement and aerodynamic state.
2. Compute aerodynamic loads.
3. Transfer aerodynamic loads to the structural mesh.
4. Solve structural equilibrium.
5. Transfer structural displacements to the fluid mesh.
6. Solve the fluid mesh deformation equations.
7. Update the computational fluid mesh.
8. Solve the aerodynamic equations on the deformed mesh.
9. Evaluate the coupled aeroelastic residual.
10. Repeat until convergence.

The authors employ one block Gauss-Seidel step per quasi-Newton-like iteration.

### Discipline-Specific Linear Solvers

| Subproblem | Numerical solver |
|---|---|
| Structural equilibrium | Sparse direct solver |
| Fluid mesh deformation | Jacobi-preconditioned conjugate gradient |
| Linearized aerodynamic equations | GMRES |
| Aerodynamic preconditioning | Restricted Additive Schwarz |

This partitioned architecture allows the individual physical subsystems to retain numerical methods appropriate to their mathematical properties.

## Coupled Aeroelastic Sensitivity Analysis

The coupled sensitivity formulation is one of the most important contributions of the paper.

Let the optimization criterion be:

$$
q_j=q_j(\mathbf{s},\mathbf{u},\mathbf{x},\mathbf{w})
$$

The criterion may represent:

- Structural mass.
- Aerodynamic lift.
- Aerodynamic drag.
- Lift-to-drag ratio.
- Structural displacement.
- Structural stress.
- Structural strain energy.

The total derivative with respect to design variable $s_i$ is:

$$
\boxed{
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
+
\frac{\partial q_j}{\partial\mathbf{u}}
\frac{d\mathbf{u}}{ds_i}
+
\frac{\partial q_j}{\partial\mathbf{x}}
\frac{d\mathbf{x}}{ds_i}
+
\frac{\partial q_j}{\partial\mathbf{w}}
\frac{d\mathbf{w}}{ds_i}
}
$$

The total derivative contains both explicit and implicit design dependencies.

The implicit terms arise because changing the material distribution modifies the structural deformation, computational fluid mesh, and aerodynamic flow.

## Direct Sensitivity Analysis

The coupled governing equations satisfy:

$$
\mathbf{G}(\mathbf{s},\mathbf{y})
=
\mathbf{0}
$$

Differentiating with respect to a design variable gives:

$$
\frac{\partial\mathbf{G}}{\partial s_i}
+
\frac{\partial\mathbf{G}}{\partial\mathbf{y}}
\frac{d\mathbf{y}}{ds_i}
=
0
$$

Therefore:

$$
\boxed{
\mathbf{A}
\frac{d\mathbf{y}}{ds_i}
=
-
\frac{\partial\mathbf{G}}{\partial s_i}
}
$$

The direct sensitivity method requires the solution of a linearized coupled aeroelastic system for each design variable.

For a topology optimization problem containing thousands of design variables, this approach becomes computationally prohibitive.

For the second numerical example:

$$
n_{\mathrm{DV}}=6464
$$

A direct sensitivity method would potentially require thousands of coupled linearized solutions per optimization iteration.

## Discrete Adjoint Formulation

The authors instead employ an analytical adjoint formulation derived from the discretized aeroelastic governing equations.

Define the adjoint vector:

$$
\mathbf{a}
=
\begin{bmatrix}
\mathbf{a}_u\\
\mathbf{a}_x\\
\mathbf{a}_w
\end{bmatrix}
$$

where:

- $\mathbf{a}_u$ is the structural adjoint.
- $\mathbf{a}_x$ is the fluid mesh adjoint.
- $\mathbf{a}_w$ is the aerodynamic adjoint.

Define the augmented response:

$$
\mathcal{L}
=
q_j
-
\mathbf{a}^{T}\mathbf{G}
$$

Because the governing equations are satisfied:

$$
\mathcal{L}=q_j
$$

Differentiating gives:

$$
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\mathbf{a}^{T}
\frac{\partial\mathbf{G}}{\partial s_i}
+
\left(
\frac{\partial q_j}{\partial\mathbf{y}}
-
\mathbf{a}^{T}
\frac{\partial\mathbf{G}}{\partial\mathbf{y}}
\right)
\frac{d\mathbf{y}}{ds_i}
$$

The implicit state derivative is eliminated by selecting the adjoint vector such that:

$$
\boxed{
\mathbf{A}^{T}\mathbf{a}
=
\left(
\frac{\partial q_j}{\partial\mathbf{y}}
\right)^{T}
}
$$

The total derivative becomes:

$$
\boxed{
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\mathbf{a}^{T}
\frac{\partial\mathbf{G}}{\partial s_i}
}
$$

Expanding the three-field residual gives:

$$
\boxed{
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\mathbf{a}_u^{T}
\frac{\partial\mathbf{S}}{\partial s_i}
-
\mathbf{a}_x^{T}
\frac{\partial\mathbf{D}}{\partial s_i}
-
\mathbf{a}_w^{T}
\frac{\partial\mathbf{F}}{\partial s_i}
}
$$

> [!important] Computational Advantage
> The adjoint method requires a coupled adjoint solution for each state-dependent scalar optimization criterion rather than for each structural design variable. This makes the method particularly suitable for topology optimization, where the number of design variables greatly exceeds the number of objectives and constraints.

## Coupled Adjoint Block System

The transpose of the three-field aeroelastic Jacobian gives:

$$
\boxed{
\begin{bmatrix}
\mathbf{S}_{\mathbf{u}}^{T}
&
\mathbf{D}_{\mathbf{u}}^{T}
&
\mathbf{0}
\\
\mathbf{S}_{\mathbf{x}}^{T}
&
\mathbf{D}_{\mathbf{x}}^{T}
&
\mathbf{F}_{\mathbf{x}}^{T}
\\
\mathbf{S}_{\mathbf{w}}^{T}
&
\mathbf{0}
&
\mathbf{F}_{\mathbf{w}}^{T}
\end{bmatrix}
\begin{bmatrix}
\mathbf{a}_u\\
\mathbf{a}_x\\
\mathbf{a}_w
\end{bmatrix}
=
\begin{bmatrix}
q_{\mathbf{u}}^{T}\\
q_{\mathbf{x}}^{T}\\
q_{\mathbf{w}}^{T}
\end{bmatrix}
}
$$

The individual adjoint equations are:

### Structural Adjoint

$$
\boxed{
\mathbf{S}_{\mathbf{u}}^{T}\mathbf{a}_u
=
q_{\mathbf{u}}^{T}
-
\mathbf{D}_{\mathbf{u}}^{T}\mathbf{a}_x
}
$$

### Aerodynamic Adjoint

$$
\boxed{
\mathbf{F}_{\mathbf{w}}^{T}\mathbf{a}_w
=
q_{\mathbf{w}}^{T}
-
\mathbf{S}_{\mathbf{w}}^{T}\mathbf{a}_u
}
$$

### Fluid Mesh Adjoint

$$
\boxed{
\mathbf{D}_{\mathbf{x}}^{T}\mathbf{a}_x
=
q_{\mathbf{x}}^{T}
-
\mathbf{S}_{\mathbf{x}}^{T}\mathbf{a}_u
-
\mathbf{F}_{\mathbf{x}}^{T}\mathbf{a}_w
}
$$

These equations demonstrate that the individual disciplinary adjoints cannot generally be solved independently.

The adjoint variables must satisfy the complete coupled system.

## Structural Topology Sensitivities

For internal density design variables, the aerodynamic surface topology and fluid mesh reference geometry remain fixed.

Assuming that the material density affects only the structural stiffness explicitly:

$$
\frac{\partial\mathbf{D}}{\partial s_i}
=
0
$$

and:

$$
\frac{\partial\mathbf{F}}{\partial s_i}
=
0
$$

The total derivative simplifies to:

$$
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\mathbf{a}_u^{T}
\frac{\partial\mathbf{S}}{\partial s_i}
$$

Using the structural residual derivative:

$$
\frac{\partial\mathbf{S}}{\partial s_i}
=
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
$$

gives:

$$
\boxed{
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\mathbf{a}_u^{T}
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
}
$$

Substituting the SIMP derivative:

$$
\boxed{
\frac{dq_j}{ds_i}
=
\frac{\partial q_j}{\partial s_i}
-
\beta s_i^{\beta-1}
\mathbf{a}_{u,e}^{T}
\mathbf{K}_e^0
\mathbf{u}_e
}
$$

This elemental expression assumes one independent density variable per element. Grouped design variables require summation over the corresponding elements.

Although the final gradient expression involves the structural adjoint, the aerodynamic and mesh adjoints are still required to compute the correct coupled structural adjoint.

> [!important] Principal Methodological Result
> Aerodynamic objective sensitivities with respect to internal structural topology variables can be expressed through an elemental structural stiffness derivative. However, the structural adjoint appearing in this expression contains the complete aerodynamic and mesh deformation coupling information.

## Aerodynamic Drag Sensitivity

Consider aerodynamic drag:

$$
q=D(\mathbf{x},\mathbf{w})
$$

For internal structural density variables:

$$
\frac{\partial D}{\partial s_i}=0
$$

Nevertheless:

$$
\frac{dD}{ds_i}
\neq0
$$

because the material distribution modifies the aeroelastic deformation.

Under the previously stated assumptions:

$$
\boxed{
\frac{dD}{ds_i}
=
-
\mathbf{a}_{u,D}^{T}
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
}
$$

where $\mathbf{a}_{u,D}$ is the structural component of the coupled drag adjoint.

This derivative captures the design dependency:

$$
s_i
\rightarrow
\mathbf{K}
\rightarrow
\mathbf{u}
\rightarrow
\mathbf{x}
\rightarrow
\mathbf{w}
\rightarrow
D
$$

including the feedback of aerodynamic loads on structural deformation.

The same approach can be applied to aerodynamic lift:

$$
\frac{dL}{ds_i}
=
-
\mathbf{a}_{u,L}^{T}
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
$$

## Lift-to-Drag Ratio Sensitivity

For the aerodynamic efficiency metric:

$$
q=\frac{L}{D}
$$

the total derivative is:

$$
\boxed{
\frac{d(L/D)}{ds_i}
=
\frac{1}{D}
\frac{dL}{ds_i}
-
\frac{L}{D^2}
\frac{dD}{ds_i}
}
$$

Alternatively, the lift-to-drag ratio can be treated directly as a scalar adjoint response.

Its state derivative is:

$$
\frac{\partial(L/D)}{\partial\mathbf{y}}
=
\frac{1}{D}
\frac{\partial L}{\partial\mathbf{y}}
-
\frac{L}{D^2}
\frac{\partial D}{\partial\mathbf{y}}
$$

A corresponding coupled adjoint solution provides the complete gradient with respect to all structural design variables.

## Staggered Coupled Adjoint Solution

Direct factorization of the complete coupled adjoint matrix becomes impractical for large aerodynamic discretizations.

The authors therefore employ a staggered adjoint solution procedure, summarized in Table 2 on page 33.

The adjoint iteration proceeds in the following order:

1. Compute the converged primal aeroelastic equilibrium.
2. Initialize the adjoint mesh displacement state.
3. Solve the structural adjoint using the current mesh adjoint.
4. Under-relax the structural adjoint.
5. Solve the aerodynamic adjoint using the updated structural adjoint.
6. Solve the interior fluid mesh adjoint.
7. Compute the interface mesh adjoint.
8. Evaluate the complete coupled adjoint residual.
9. Repeat until convergence.

### Structural Adjoint Under-Relaxation

The structural adjoint is updated using:

$$
\mathbf{a}_u^{(k+1)}
=
(1-\theta)\mathbf{a}_u^{(k)}
+
\theta\widetilde{\mathbf{a}}_u^{(k+1)}
$$

where:

$$
0<\theta<1
$$

and:

- $\widetilde{\mathbf{a}}_u^{(k+1)}$ is the newly computed structural adjoint.
- $\theta$ is the relaxation parameter.

The under-relaxation improves the numerical stability of the staggered adjoint iteration.

### Adjoint Convergence

The adjoint residual is:

$$
\mathbf{R}_a
=
\mathbf{A}^{T}\mathbf{a}
-
q_{\mathbf{y}}^{T}
$$

Convergence is determined using:

$$
\boxed{
\frac{
\|\mathbf{R}_a^{(k+1)}\|
}{
\|\mathbf{R}_a^{(0)}\|
}
\leq
\epsilon_{\mathrm{SA}}
}
$$

where $\epsilon_{\mathrm{SA}}$ is the prescribed sensitivity analysis tolerance.

> [!note] Partitioned Adjoint
> The staggered adjoint procedure preserves the individual structural, aerodynamic, and mesh deformation solvers while recovering the coupled adjoint solution through iterative exchange of adjoint information.

## Computational Complexity of the Adjoint

For conventional structural compliance optimization, the structural equilibrium problem may be self-adjoint.

For example:

$$
\mathbf{K}\mathbf{u}
=
\mathbf{f}
$$

and:

$$
C=\mathbf{f}^{T}\mathbf{u}
$$

For fixed loading and symmetric stiffness:

$$
\mathbf{a}_u=\mathbf{u}
$$

The compliance gradient is then:

$$
\frac{dC}{ds_i}
=
-
\mathbf{u}^{T}
\frac{\partial\mathbf{K}}{\partial s_i}
\mathbf{u}
$$

However, the aeroelastic optimization problem is not generally self-adjoint.

The reasons include:

- Aerodynamic loads depend on structural deformation.
- Aerodynamic residuals depend on the deformed mesh.
- The complete aeroelastic Jacobian is nonsymmetric.
- Aerodynamic objectives depend on coupled aerodynamic and structural states.

Consequently, a separate coupled adjoint solution is generally required for each state-dependent scalar response.

The authors note that the computational cost of an iterative coupled adjoint solution can be comparable to that of the primal aeroelastic analysis.

## Sequential Augmented Lagrangian Optimization

The authors employ a Sequential Augmented Lagrangian method to solve the large-scale nonlinear topology optimization problem.

The general optimization problem is:

$$
\begin{aligned}
\min_{\mathbf{s}}\quad
& f(\mathbf{s})\\
\text{subject to}\quad
& h_j(\mathbf{s})=0\\
& g_k(\mathbf{s})\leq0\\
& \mathbf{s}_{\min}
\leq
\mathbf{s}
\leq
\mathbf{s}_{\max}
\end{aligned}
$$

The governing aeroelastic equations are satisfied through the coupled analysis.

The remaining nonlinear constraints are incorporated into an augmented Lagrangian function.

An equivalent standard augmented Lagrangian representation is:

$$
\mathcal{L}_A
=
f(\mathbf{s})
+
\sum_j
\left[
\lambda_jh_j
+
\frac{r}{2}h_j^2
\right]
+
\frac{1}{2r}
\sum_k
\left[
\max(0,\mu_k+rg_k)^2
-
\mu_k^2
\right]
$$

where:

- $\lambda_j$ are equality constraint multipliers.
- $\mu_k$ are inequality constraint multipliers.
- $r$ is the penalty parameter.

The optimization procedure consists of two nested loops.

### Inner Optimization Loop

For fixed Lagrange multipliers and penalty parameters:

$$
\min_{\mathbf{s}}
\mathcal{L}_A(\mathbf{s})
$$

subject to the simple design variable bounds.

The bound-constrained problem is solved using a limited-memory quasi-Newton algorithm.

The authors reference the algorithm of Byrd et al. (1995), associated with the L-BFGS-B family of methods.

### Outer Optimization Loop

The Lagrange multipliers and penalty parameters are updated.

Representative multiplier updates are:

$$
\lambda_j^{(k+1)}
=
\lambda_j^{(k)}
+
rh_j(\mathbf{s}^{(k)})
$$

and:

$$
\mu_k^{(k+1)}
=
\max
\left(
0,
\mu_k^{(k)}
+
rg_k(\mathbf{s}^{(k)})
\right)
$$

The paper employs the update strategy developed by Conn et al. (1991).

The inner and outer optimization procedures continue until the required convergence conditions are satisfied.

## Motivation for the Optimization Algorithm

Conventional topology optimization frequently employs:

- Optimality criteria methods.
- Sequential linear programming.
- Sequential convex programming.
- Method of Moving Asymptotes.

The authors argue that strongly coupled aeroelastic optimization introduces substantial second-order interactions between design variables.

These interactions arise because changes in one structural region may alter:

- Global structural deformation.
- Aerodynamic pressure distribution.
- Structural loading elsewhere.
- Aerodynamic lift and drag.
- The effectiveness of other structural reinforcement regions.

The authors report that separable approximations may be inadequate for some highly nonlinear aeroelastic optimization problems.

They therefore propose the limited-memory quasi-Newton method within the augmented Lagrangian framework.

The quasi-Newton method incorporates approximate second-order information without explicitly storing a dense Hessian matrix.

> [!warning] Interpretation
> The paper motivates SAL based on the authors' experience with strongly nonlinear coupled optimization problems. It does not establish that MMA is universally unsuitable for aeroelastic topology optimization.

## Complete Optimization Workflow

1. Define the undeformed aerodynamic geometry.
2. Define the structural design domain.
3. Generate the structural finite element mesh.
4. Generate the aerodynamic computational mesh.
5. Initialize the material density distribution.
6. Interpolate structural material properties using SIMP.
7. Assemble the structural stiffness matrix.
8. Solve the coupled aeroelastic equilibrium.
9. Evaluate aerodynamic and structural optimization criteria.
10. Solve the coupled adjoint equations.
11. Compute total derivatives with respect to the structural densities.
12. Apply sensitivity filtering.
13. Construct the augmented Lagrangian objective and gradient.
14. Update the structural design variables using the limited-memory quasi-Newton method.
15. Update Lagrange multipliers and penalty parameters.
16. Continue until optimization convergence.
17. Interpret the optimized density distribution as a conceptual structural layout.

## Numerical Example I: Layered Plate Wing

The first example investigates the importance of deformation-dependent aerodynamic loading.

The wing is represented by a three-layer plate model.

The middle layer is retained as a permanent structural component.

The upper and lower layers constitute the topology optimization design domain.

The material distributions in the upper and lower layers are constrained to be identical.

The optimized density distribution represents the conceptual arrangement of internal structural stiffeners.

### Geometric and Numerical Parameters

| Parameter | Value |
|---|---:|
| Airfoil | NACA 0012 |
| Wing configuration | Backward-swept tapered wing |
| Structural plate elements | 12,960 |
| Structural design variables | 3,240 |
| Fluid grid points | 19,384 |
| Total plate thickness | 0.1025 m |
| Middle-to-total thickness ratio | 0.024 |
| Young's modulus | 148 GPa |
| Poisson's ratio | 0.3 |
| Bulk material density | 2,700 kg/m³ |
| SIMP exponent | 3.5 |
| Initial relative density | 0.50 |
| Mach number | 0.8 |
| Altitude | 10,000 m |
| Angle of attack | 5 degrees |

The middle layer is intentionally made relatively thin to amplify aeroelastic deformation effects.

Figure 3 on page 34 illustrates the structural design domain.

Figure 4 on page 35 presents the aerodynamic mesh and pressure contours of the undeformed wing.

## Comparison Between FSI and Constant Pressure Optimization

Two optimization formulations are investigated.

### Case FSI: Coupled Aeroelastic Optimization

The aerodynamic loading is recomputed as the structural material distribution changes.

The optimization problem is:

$$
\begin{aligned}
\min_{\boldsymbol{\rho}}\quad
& m\\
\text{subject to}\quad
& L\geq0.9L_{\mathrm{rigid}}\\
& D\leq1.025D_{\mathrm{rigid}}\\
& v_C\leq v_{\max}\\
& v_D\leq v_{\max}
\end{aligned}
$$

The reference aerodynamic quantities are:

$$
L_{\mathrm{rigid}}
=
23.65\ \mathrm{kN}
$$

$$
D_{\mathrm{rigid}}
=
1.69\ \mathrm{kN}
$$

The maximum allowable vertical displacement is:

$$
v_{\max}
=
0.3\ \mathrm{m}
$$

The displacement limit corresponds to 10% of the wing span.

The optimization simultaneously considers aerodynamic performance and structural deformation.

### Case CPR: Constant Aerodynamic Pressure

The aerodynamic pressure is computed for the rigid configuration and subsequently held constant throughout structural optimization.

The optimization problem is:

$$
\begin{aligned}
\min_{\boldsymbol{\rho}}\quad
& m\\
\text{subject to}\quad
& v_C\leq v_{\max}\\
& v_D\leq v_{\max}\\
& \Pi^i\leq\Pi_{\max}^i
\end{aligned}
$$

where:

$$
\Pi^i
=
\frac{1}{2}
\mathbf{u}^{T}\mathbf{K}\mathbf{u}
$$

is the structural strain energy.

The strain energy limit is selected using the optimized FSI configuration:

$$
\Pi_{\max}^i
=
740.66\ \mathrm{J}
$$

The aerodynamic lift and drag constraints cannot be directly enforced in the CPR formulation because the aerodynamic pressure is not updated.

## Case FSI: Optimization Results

Table 4 on page 36 compares the initial and optimized aeroelastic configurations.

| Parameter | Initial | Optimized |
|---|---:|---:|
| Mass | 817.755 kg | 114.441 kg |
| Lift | 22.599 kN | 21.090 kN |
| Drag | 1.590 kN | 1.751 kN |
| Displacement at C | 0.085 m | 0.209 m |
| Displacement at D | 0.082 m | 0.303 m |

The final mass is:

$$
\frac{114.441}{817.755}
\times100
=
13.99\%
$$

of the initial mass.

The corresponding mass reduction is:

$$
\boxed{
\Delta m
=
86.01\%
}
$$

The large mass reduction should be interpreted relative to the initial uniformly distributed material in the plate design domain.

It does not represent an 86% reduction in the structural mass of a conventional transport aircraft wing.

The lift, drag, and displacement constraint at point D are active at the optimized configuration.

The authors acknowledge small constraint violations associated with the external penalty component of the optimization algorithm.

## Case CPR: Optimization Results

The constant-pressure optimization reduces the mass to approximately:

$$
11.07\%
$$

of its initial value.

This corresponds to a mass reduction of:

$$
88.93\%
$$

The displacement constraint at point D and the strain energy constraint are active.

The final strain energy is:

$$
\Pi^i
=
741.354\ \mathrm{J}
$$

Although the CPR design is lighter than the FSI design, its aerodynamic performance must be evaluated by performing a separate coupled aeroelastic analysis.

## Aeroelastic Comparison of the Optimized Designs

Both optimized structures are subsequently evaluated under fully coupled aeroelastic loading.

Table 6 on page 36 reports:

| Parameter | FSI optimum | CPR optimum |
|---|---:|---:|
| Lift | 21.090 kN | 21.709 kN |
| Drag | 1.751 kN | 4.034 kN |
| Lift-to-drag ratio | 12.04 | 5.38 |

The drag ratio is:

$$
\frac{D_{\mathrm{CPR}}}
{D_{\mathrm{FSI}}}
=
\frac{4.034}{1.751}
=
2.304
$$

The CPR configuration therefore produces approximately:

$$
130.4\%
$$

more drag than the FSI configuration.

Equivalently, the FSI configuration produces:

$$
\boxed{
56.6\%
}
$$

less drag than the CPR configuration.

The lift-to-drag ratio improvement relative to the CPR configuration is approximately:

$$
123.8\%
$$

> [!success] Principal Quantitative Result
> Neglecting fluid-structure interaction during structural topology optimization produces a lighter structure but one with more than twice the aerodynamic drag when evaluated in its actual aeroelastically deformed configuration.

## Physical Interpretation of the Layered Plate Results

Figure 5 on page 36 compares the optimized material distributions.

The two optimization formulations produce considerably different structural reinforcement patterns.

Figures 6 and 7 on page 37 compare the corresponding aeroelastically deformed shapes and aerodynamic pressure contours.

The CPR optimum exhibits:

- Large local leading-edge deformation.
- A deformation pattern resembling local buckling.
- A stronger aerodynamic shock.
- Substantially increased aerodynamic drag.

The FSI optimum exhibits:

- A more aerodynamically favorable deformed shape.
- Reduced local aerodynamic surface distortion.
- A weaker shock relative to the CPR optimum.
- Substantially lower drag.

The difference demonstrates that minimizing structural mass under fixed aerodynamic loading does not necessarily preserve aerodynamic performance.

> [!important] Physical Mechanism
> Structural material redistribution changes the loaded aerodynamic geometry. At transonic conditions, relatively localized geometric distortions can modify shock strength and pressure distribution, producing substantial aerodynamic penalties.

The observed buckling-like deformation is a description of the deformation pattern, not a prediction of nonlinear structural buckling.

The structural formulation remains linear elastic.

## Conceptual Interpretation of the Optimized Topology

Figure 8 on page 38 illustrates how the optimized density distribution may be interpreted as a practical structural arrangement.

The topology optimization results can guide the selection of:

- Number of spars.
- Spar locations.
- Number of ribs.
- Rib orientations.
- Locations of additional structural stiffeners.

The authors do not claim that the raw density distribution is directly manufacturable.

Instead, it serves as a conceptual design from which a practical structural arrangement can be developed.

## Important Distinction: CPR Versus Jig-Shape Optimization

The authors explicitly distinguish the constant-pressure comparison from the conventional jig-shape approach.

The CPR formulation neglects fluid-structure interaction during structural optimization.

A jig-shape procedure can account for aeroelastic deformation through repeated aerodynamic and structural design iterations.

Consequently, the poor performance of the CPR optimum should not be interpreted as proof that all sequential aeroelastic design methodologies necessarily produce similarly poor results.

The CPR case serves as a controlled demonstration of the importance of deformation-dependent aerodynamic loading.

## Numerical Example II: Three-Dimensional Rib-Spar Wing

The second numerical example applies the methodology to a more detailed three-dimensional wing structure.

Unlike the layered plate example, the optimization starts from a predefined internal structural arrangement.

The initial structure consists of:

- Two spars.
- Twenty evenly spaced ribs.
- An external aerodynamic skin.

The internal ribs and spars constitute the structural design domain.

The external skin is retained and is not subject to topology optimization.

The optimization determines:

- Which structural members are necessary.
- Where material can be removed.
- How the geometry of the remaining structural members should evolve.
- How the internal material distribution affects aerodynamic performance.

## Structural and Aerodynamic Parameters

| Parameter | Value |
|---|---:|
| Airfoil | NACA 2412 |
| Initial spars | 2 |
| Initial ribs | 20 |
| Internal structural elements | 25,856 |
| Skin shell elements | 15,424 |
| Structural design variables | 6,464 |
| Fluid grid points | 28,740 |
| Young's modulus | 74 GPa |
| Poisson's ratio | 0.3 |
| Bulk material density | 2,700 kg/m³ |
| Spar thickness | 0.020 m |
| Rib thickness | 0.0025 m |
| Skin thickness | 0.0025 m |
| SIMP exponent | 3.0 |
| Initial relative density | 1.0 |
| Mach number | 0.8 |
| Altitude | 10,000 m |
| Angle of attack | 5 degrees |

The internal structural mesh consists of two overlapping triangular discretizations with cross diagonals to reduce mesh-orientation dependency.

Each design variable controls a group of four corresponding structural elements.

Figure 9 on page 38 illustrates:

- Wing planform.
- Internal structural design domain.
- External aerodynamic skin.
- Aerodynamic surface mesh.

## Physical Roles of Ribs and Spars

The authors perform preliminary aeroelastic analyses of configurations without ribs and without spars.

Figure 10 on page 39 illustrates the resulting large local and global deformations.

### Configuration Without Ribs

Removing the ribs leads to:

- Large local skin deformation.
- Loss of the intended aerodynamic surface geometry.
- Severe aerodynamic performance penalties.

The principal role of the ribs is therefore to maintain the aerodynamic shape of the wing skin.

### Configuration Without Spars

Removing the spars leads to:

- Excessive global structural flexibility.
- Large wing deformation.
- Increased structural stress in the skin.
- Insufficient stiffness to support aerodynamic loads.

The principal role of the spars is to provide global structural stiffness.

> [!important] Structural Design Insight
> Internal structural members serve both load-carrying and aerodynamic shape-preservation functions. An aeroelastic topology optimization formulation must account for both mechanisms.

## Rib-Spar Wing Optimization Problem

The objective is to minimize the structural mass within the internal design domain.

The constraints consider:

1. Aerodynamic lift relative to structural weight.
2. Aerodynamic lift-to-drag ratio.
3. Maximum von Mises stress in the skin.

The optimization problem is:

$$
\begin{aligned}
\min_{\boldsymbol{\rho}}\quad
& m\\
\text{subject to}\quad
&
\frac{
L+g(m-m_{\mathrm{initial}})
}{
L_{\mathrm{initial}}
}
-1
\geq0\\
&
\frac{
L/D
}{
(L/D)_{\mathrm{initial}}
}
-1
\geq0\\
&
1-
\frac{
\sigma_{\max}
}{
\sigma_{\max,\mathrm{initial}}
}
\geq0
\end{aligned}
$$

where $g$ is the gravitational acceleration.

### Mass-Dependent Lift Constraint

The lift constraint can be rearranged as:

$$
\boxed{
L
\geq
L_{\mathrm{initial}}
-
g(m-m_{\mathrm{initial}})
}
$$

This is the algebraic form of the expression printed in Table 7.

However, the authors' accompanying physical explanation states that the required lift may decrease as structural weight decreases.

That intended physical relationship would instead be:

$$
\boxed{
L
\geq
L_{\mathrm{initial}}
+
g(m-m_{\mathrm{initial}})
}
$$

or equivalently:

$$
L-gm
\geq
L_{\mathrm{initial}}
-
gm_{\mathrm{initial}}
$$

The intended formulation allows a reduction in required aerodynamic lift when structural mass is reduced.

> [!warning] Sign Convention
> The printed lift constraint in Table 7 appears inconsistent with the accompanying physical explanation and the reported optimization results if gravitational acceleration is taken as a positive scalar. The original implementation or gravitational sign convention should be verified before reproducing this constraint.

### Aerodynamic Efficiency Constraint

The optimized wing must maintain or improve its aerodynamic efficiency:

$$
\frac{L}{D}
\geq
\left(\frac{L}{D}\right)_{\mathrm{initial}}
$$

### Structural Stress Constraint

The maximum von Mises stress in the skin must not exceed its initial value:

$$
\sigma_{\max}
\leq
\sigma_{\max,\mathrm{initial}}
$$

The stress constraint applies to the retained aerodynamic skin.

It is not a comprehensive stress constraint over every optimized internal structural member.

## Stress Aggregation

The authors approximate the maximum von Mises stress using a Kreisselmeier-Steinhauser aggregation function.

Define the normalized elemental stress:

$$
g_i
=
\frac{\sigma_{\mathrm{VM},i}}
{\sigma_{\mathrm{ref}}}
-1
$$

A representative upper-bound KS aggregation is:

$$
\boxed{
g_{\mathrm{KS}}
=
\frac{1}{\kappa}
\ln
\left(
\sum_{i=1}^{n_\sigma}
e^{\kappa g_i}
\right)
}
$$

where:

- $\kappa$ is the aggregation parameter.
- $n_\sigma$ is the number of stress evaluation points.

The aggregated constraint is:

$$
g_{\mathrm{KS}}\leq0
$$

The KS function satisfies:

$$
\max_i(g_i)
\leq
g_{\mathrm{KS}}
\leq
\max_i(g_i)
+
\frac{\ln n_\sigma}{\kappa}
$$

The corresponding derivative is:

$$
\frac{dg_{\mathrm{KS}}}{ds_j}
=
\sum_i
\omega_i
\frac{dg_i}{ds_j}
$$

where:

$$
\omega_i
=
\frac{
e^{\kappa g_i}
}{
\sum_k e^{\kappa g_k}
}
$$

Stress aggregation reduces a potentially large number of local stress constraints to a single differentiable scalar response.

This is particularly advantageous when using an adjoint sensitivity method.

## Rib-Spar Wing Optimization Results

Table 8 on page 40 reports the following results.

| Parameter | Initial | Optimized | Change |
|---|---:|---:|---:|
| Internal structural mass | 1556.100 kg | 790.400 kg | -49.21% |
| Lift | 32.307 kN | 30.652 kN | -5.12% |
| Drag | 3.223 kN | 2.911 kN | -9.68% |
| Lift-to-drag ratio | 10.023 | 10.528 | +5.04% |

### Structural Mass Reduction

$$
\Delta m
=
1556.1-790.4
=
765.7\ \mathrm{kg}
$$

The percentage reduction is:

$$
\boxed{
\frac{765.7}{1556.1}
\times100
=
49.21\%
}
$$

### Aerodynamic Drag Reduction

$$
\boxed{
\frac{3.223-2.911}{3.223}
\times100
=
9.68\%
}
$$

### Aerodynamic Efficiency Improvement

$$
\boxed{
\frac{10.528-10.023}{10.023}
\times100
=
5.04\%
}
$$

> [!success] Principal Quantitative Result
> The three-dimensional rib-spar topology optimization reduces the internal structural design-domain mass by approximately 49.2%, decreases aerodynamic drag by approximately 9.7%, and increases the lift-to-drag ratio by approximately 5.0%.

The reported mass reduction applies to the internal structural design domain rather than the complete aircraft or complete wing including all non-design components.

## Coupled Mass-Lift-Drag Mechanism

The authors identify an important multidisciplinary feedback mechanism.

Reducing structural mass permits a reduction in the required aerodynamic lift.

The reduced lift requirement decreases aerodynamic loading.

The reduced aerodynamic loading can allow further structural mass reduction while satisfying the stress constraint.

The resulting feedback can be summarized as:

$$
\text{Structural mass reduction}
$$

$$
\Downarrow
$$

$$
\text{Reduced required lift}
$$

$$
\Downarrow
$$

$$
\text{Reduced aerodynamic loading}
$$

$$
\Downarrow
$$

$$
\text{Reduced structural stiffness requirement}
$$

$$
\Downarrow
$$

$$
\text{Further structural mass reduction}
$$

The reduction in lift also contributes to reduced induced drag.

However, the improvement in lift-to-drag ratio demonstrates that the drag reduction is proportionally greater than the lift reduction.

At the optimized configuration, the mass-dependent lift constraint and the maximum skin stress constraint are active.

## Optimized Internal Structural Topology

Figure 11 on page 39 illustrates the optimized three-dimensional material distribution.

The authors visualize the material distribution using two relative density thresholds:

$$
\frac{\rho}{\rho_0}\geq0.50
$$

and:

$$
\frac{\rho}{\rho_0}\geq0.75
$$

The comparison reveals that some intermediate-density material remains in the optimized structure.

The optimized topology contains:

- Retained principal load-carrying structural members.
- Selective material removal from the initial ribs and spars.
- Material concentrations associated with maintaining the aerodynamic skin geometry.
- Regions of intermediate-density material.

Figure 12 on page 40 illustrates the optimized deformed aerodynamic shape and pressure distribution.

## Intermediate-Density Material

An interesting observation is that some porous material remains in the optimized configuration despite SIMP penalization.

The authors suggest that low-density foam-like materials may be beneficial for flexible aeroelastic structures.

Such material may provide:

- Local support to the aerodynamic skin.
- Preservation of aerodynamic surface geometry.
- Resistance to localized deformation.
- Improved aerodynamic performance at relatively low mass.

The intermediate-density material is particularly evident near the upper aerodynamic surface.

> [!note] Interpretation of Gray Material
> Intermediate-density material is not necessarily undesirable from a multidisciplinary performance perspective. Material with relatively low stiffness may still be valuable if it preserves an aerodynamically favorable surface geometry.

However, the paper does not establish that a specific physical foam material reproduces the optimized SIMP interpolation.

This remains a conceptual interpretation rather than an experimentally validated material design.

## Comparison of the Two Numerical Examples

| Feature | Layered plate wing | Three-dimensional rib-spar wing |
|---|---|---|
| Initial structural layout | Distributed design layers | Predefined ribs and spars |
| Structural design variables | 3,240 | 6,464 |
| Airfoil | NACA 0012 | NACA 2412 |
| SIMP exponent | 3.5 | 3.0 |
| Objective | Mass minimization | Mass minimization |
| Aerodynamic constraints | Lift and drag | Mass-dependent lift and L/D |
| Structural constraints | Displacements | Maximum skin stress |
| Coupled mass reduction | 86.01% | 49.21% |
| Main finding | Importance of design-dependent loads | Optimization of realistic internal members |
| Design interpretation | Conceptual stiffener generation | Rib-spar material redistribution |

## Important Physical Insights

### 1. Aerodynamic Loads Are Design Dependent

In conventional structural optimization:

$$
\mathbf{K}(\mathbf{s})\mathbf{u}
=
\mathbf{f}
$$

with:

$$
\frac{d\mathbf{f}}{d\mathbf{s}}
=
0
$$

In coupled aeroelastic optimization:

$$
\mathbf{K}(\mathbf{s})\mathbf{u}
=
\mathbf{f}^{a}(\mathbf{x},\mathbf{w})
$$

and generally:

$$
\frac{d\mathbf{f}^{a}}{d\mathbf{s}}
\neq0
$$

The material distribution modifies both the structural stiffness and the equilibrium aerodynamic loading.

Neglecting this dependency may produce structurally efficient but aerodynamically inferior designs.

### 2. Structural Topology Controls Aerodynamic Shape

Even when the undeformed aerodynamic geometry is fixed, the loaded aerodynamic geometry remains a function of the structural material distribution.

Therefore:

$$
D=D(\boldsymbol{\rho})
$$

and:

$$
L=L(\boldsymbol{\rho})
$$

through the coupled aeroelastic equilibrium.

Internal structural topology variables can consequently be used to control aerodynamic performance indirectly.

### 3. Local Structural Deformation Can Dominate Aerodynamic Performance

Aerodynamic performance is not determined exclusively by global wing bending or tip displacement.

Local skin deformation can substantially alter:

- Surface pressure.
- Shock strength.
- Aerodynamic loading.
- Wave drag.

This explains why conventional global displacement or strain energy constraints may be insufficient to preserve aerodynamic performance.

### 4. Structural Stiffness Is Not the Only Relevant Design Metric

A structure that is optimal with respect to compliance or strain energy may not be optimal with respect to aerodynamic drag.

The relevant structural stiffness distribution depends on the aerodynamic consequences of deformation.

Consequently, aerodynamic performance metrics should be incorporated directly when they constitute important design objectives.

### 5. Coupled Adjoints Enable Large-Scale Aeroelastic Topology Optimization

The numerical examples involve thousands of structural design variables.

The adjoint method avoids solving a separate coupled sensitivity system for every material density variable.

This is a fundamental computational requirement for practical high-fidelity aeroelastic topology optimization.

### 6. Fluid Mesh Sensitivities Cannot Be Neglected

The fluid mesh provides the mathematical connection between structural displacement and aerodynamic geometry.

The mesh deformation adjoint is therefore essential for recovering the complete derivative of aerodynamic objectives with respect to structural material distribution.

### 7. Structural Topology Can Preserve Aerodynamic Geometry

Structural reinforcement may be valuable not only because it carries aerodynamic loads, but also because it maintains the aerodynamic shape of the external skin.

The optimal distribution of internal structural material must account for both functions.

## Comparison With Conventional Structural Topology Optimization

| Feature | Conventional topology optimization | Coupled aeroelastic topology optimization |
|---|---|---|
| Structural loads | Prescribed | Design and deformation dependent |
| Aerodynamic state | Not considered | Explicitly solved |
| Fluid mesh deformation | Not considered | Governing subsystem |
| Structural equilibrium | Generally linear | Part of nonlinear coupled system |
| Typical objective | Compliance or mass | Mass and aerodynamic performance |
| Sensitivity analysis | Often self-adjoint | Coupled nonsymmetric adjoint |
| Aerodynamic constraints | Not directly enforced | Directly enforced |
| Structural topology | Load-carrying layout | Load carrying and aerodynamic shape control |
| Computational expense | Relatively low | Substantially higher |

## Computational Implementation

The numerical simulations are performed on a nine-node Linux PC cluster.

Each node contains:

- A 1.7 GHz Pentium 4 processor.
- 1 GB of RDRAM memory.

The nodes communicate through a 100 Mbit Ethernet network.

The computational framework demonstrates the feasibility of coupled high-fidelity topology optimization using the computing resources available in the early 2000s.

The computational challenge arises from both:

- Thousands of structural design variables.
- Large numbers of coupled aerodynamic, structural, and mesh state variables.

## Limitations

### Aerodynamic Modeling

- Inviscid Euler equations.
- No turbulence modeling.
- No viscous boundary-layer effects.
- No skin-friction drag prediction.
- No viscous flow separation.
- Steady-state aerodynamic analysis.

Although shock waves can be represented, the aerodynamic model does not capture the full viscous physics of transonic transport aircraft.

### Structural Modeling

- Linear elastic structural formulation.
- No explicit geometrically nonlinear structural mechanics.
- No nonlinear structural buckling prediction.
- No material plasticity.
- No structural failure modeling.
- Simplified structural material representation.

The linear structural formulation is particularly important when interpreting the large deformation patterns reported in the numerical examples.

### Aeroelastic Modeling

- Static aeroelastic equilibrium only.
- No dynamic flutter constraints.
- No gust response analysis.
- No limit-cycle oscillation analysis.
- No explicit aeroelastic divergence constraint.
- Potential convergence difficulties for highly flexible structures.

The paper demonstrates static aeroelastic optimization rather than direct optimization of dynamic aeroelastic stability.

### Optimization Formulation

- Fixed undeformed aerodynamic surface geometry.
- No simultaneous aerodynamic shape design variables.
- No optimization of aerodynamic surface topology.
- No holes permitted in the aerodynamic skin.
- No explicit manufacturing constraints.
- No detailed fatigue constraints.
- No comprehensive buckling constraints.
- Limited flight conditions.
- Potential intermediate-density material.
- Local gradient-based optimization.

### Practical Interpretation

The optimized density distributions provide conceptual structural layouts.

Additional engineering design is required to convert these distributions into manufacturable structural components.

The reported mass reductions should not be interpreted as directly achievable aircraft-level weight savings.

## Future Research Directions Identified by the Authors

### Aeroelastic Divergence

The authors identify aeroelastic divergence as an important issue for future investigations.

Highly flexible structures may approach static aeroelastic instability during optimization.

This can:

- Produce convergence difficulties in the coupled analysis.
- Complicate the optimization landscape.
- Generate local minima.
- Reduce the robustness of gradient-based optimization.

### Nonlinear Structural Mechanics

The authors propose extending the structural formulation to include nonlinear structural effects.

This would enable the consideration of:

- Skin buckling.
- Stiffener buckling.
- Geometrically nonlinear deformation.
- Structural instability.
- More realistic behavior of highly flexible structural configurations.

## Key Figures

| Figure | Journal page | Description |
|---|---:|---|
| Figure 1 | 28 | Conceptual aeroelastic topology optimization framework |
| Figure 2 | 29 | Material topology optimization parameterization |
| Figure 3 | 34 | Layered plate structural model and design domain |
| Figure 4 | 35 | Aerodynamic mesh and rigid-wing pressure contours |
| Figure 5 | 36 | Comparison of FSI and constant-pressure optimized topologies |
| Figure 6 | 37 | Deformed aerodynamic shape of FSI optimum |
| Figure 7 | 37 | Deformed aerodynamic shape of CPR optimum |
| Figure 8 | 38 | Practical interpretation of optimized structural supports |
| Figure 9 | 38 | Three-dimensional rib-spar wing and aerodynamic mesh |
| Figure 10 | 39 | Aeroelastic deformation without ribs or spars |
| Figure 11 | 39 | Optimized internal material distribution |
| Figure 12 | 40 | Optimized deformed aerodynamic shape and pressure contours |

### Figures Particularly Worth Revisiting

- **Figure 1:** Establishes the conceptual framework for optimizing the internal structural layout while preserving the aerodynamic surface topology.

- **Figure 5:** Demonstrates that coupled and uncoupled structural optimization produce substantially different material distributions.

- **Figures 6 and 7:** Illustrate how structural topology influences transonic aerodynamic pressure distribution and shock strength.

- **Figure 8:** Demonstrates the interpretation of a density-based topology optimization result as a practical arrangement of structural stiffeners.

- **Figure 10:** Illustrates the distinct aeroelastic functions of ribs and spars.

- **Figure 11:** Demonstrates material redistribution within an existing three-dimensional wing structure.

## Key Tables

| Table | Journal page | Description |
|---|---:|---|
| Table 1 | 32 | Staggered primal aeroelastic solution algorithm |
| Table 2 | 33 | Staggered coupled adjoint solution algorithm |
| Table 3 | 36 | FSI and constant-pressure optimization formulations |
| Table 4 | 36 | Initial and optimized FSI configuration |
| Table 5 | 36 | Initial and optimized CPR configuration |
| Table 6 | 36 | Aeroelastic comparison of FSI and CPR optima |
| Table 7 | 39 | Three-dimensional rib-spar optimization formulation |
| Table 8 | 40 | Final three-dimensional optimization results |

## Conclusions

> [!success] Principal Takeaway
> High-fidelity aeroelastic topology optimization requires the explicit consideration of the dependence of aerodynamic loading on structural material distribution and elastic deformation. By combining SIMP-based topology optimization, nonlinear Euler CFD, three-dimensional finite element analysis, and coupled analytical adjoint sensitivities, the authors demonstrate that internal structural material distributions can be optimized simultaneously for structural efficiency and aerodynamic performance.

The paper establishes the following principles:

1. Material topology optimization can be extended to strongly coupled three-dimensional fluid-structure interaction problems.

2. The structural material distribution can indirectly control aerodynamic performance through elastic deformation.

3. A three-field formulation provides a systematic representation of structural, aerodynamic, and mesh deformation coupling.

4. Analytical coupled adjoint sensitivities enable optimization involving thousands of structural design variables.

5. The complete aeroelastic adjoint problem is generally nonsymmetric and is not self-adjoint.

6. Staggered adjoint solution procedures can preserve discipline-specific numerical solvers.

7. Constant aerodynamic loading can produce misleading structural optimization results for flexible wings.

8. Aerodynamic drag can be highly sensitive to localized structural deformation and changes in shock strength.

9. Structural material serves both load-carrying and aerodynamic shape-preservation functions.

10. The optimization of a three-dimensional rib-spar structure can simultaneously reduce internal structural mass and improve aerodynamic efficiency.

11. The optimized density distribution can serve as a conceptual basis for practical structural layout development.

12. Nonlinear structural mechanics and aeroelastic instability constraints remain important extensions of the proposed methodology.

## Related Concepts

- [[Aeroelastic Topology Optimization]]
- [[Passive Aeroelastic Tailoring]]
- [[Aeroelastic Tailoring]]
- [[Density Based Topology Optimization]]
- [[SIMP]]
- [[Structural Optimization]]
- [[Design Dependent Loads]]
- [[Fluid Structure Interaction]]
- [[Three Field Aeroelastic Formulation]]
- [[Discrete Adjoint Method]]
- [[Coupled Adjoint Method]]
- [[Structural Adjoint]]
- [[Aerodynamic Adjoint]]
- [[Mesh Deformation Adjoint]]
- [[Partitioned Aeroelastic Analysis]]
- [[Partitioned Adjoint Method]]
- [[Block Gauss Seidel]]
- [[Euler Equations]]
- [[Roe Flux]]
- [[Arbitrary Lagrangian Eulerian]]
- [[Mesh Deformation]]
- [[Conservative Load Transfer]]
- [[Sequential Augmented Lagrangian]]
- [[L-BFGS-B]]
- [[Sensitivity Filtering]]
- [[Kreisselmeier Steinhauser Function]]
- [[Stress Aggregation]]
- [[Static Aeroelasticity]]
- [[Aeroelastic Divergence]]
- [[Wing Box Optimization]]
- [[Structural Layout Optimization]]
- [[High Fidelity MDO]]

## Related Papers

- [[Maute et al. (2001) - Coupled Analytical Sensitivity Analysis and Optimization of Three-Dimensional Nonlinear Aeroelastic Systems]]

- [[Maute et al. (2003) - Sensitivity Analysis and Design Optimization of Three-Dimensional Nonlinear Aeroelastic Systems by the Adjoint Method]]

- [[Martins et al. (2004) - High-Fidelity Aerostructural Design Optimization of a Supersonic Business Jet]]

- [[Maute and Reich (2006) - Integrated Multidisciplinary Topology Optimization Approach to Adaptive Wing Design]]

- [[Stanford and Beran (2011) - Optimal Structural Topology of a Platelike Wing for Subsonic Aeroelastic Stability]]

- [[De Leon et al. (2012) - Aeroelastic Tailoring Using Fiber Orientation and Topology Optimization]]

## Related References

### Coupled Aeroelastic Sensitivity Analysis

- Maute, K., Nikbay, M., and Farhat, C. (2001). Coupled analytical sensitivity analysis and optimization of three-dimensional nonlinear aeroelastic systems. AIAA Journal, 39(11), 2051–2061.

- Maute, K., Nikbay, M., and Farhat, C. (2003). Sensitivity analysis and design optimization of three-dimensional nonlinear aeroelastic systems by the adjoint method. International Journal for Numerical Methods in Engineering, 56, 911–933.

- Sobieszczanski-Sobieski, J. (1990). Sensitivity of complex, internally coupled systems. AIAA Journal, 28, 153–160.

- Ghattas, O., and Li, X. (1998). Domain decomposition methods for sensitivity analysis of a nonlinear aeroelastic problem. International Journal of Computational Fluid Dynamics, 11, 113–130.

- Møller, H., and Lund, E. (2000). Shape sensitivity analysis of strongly coupled fluid-structure interaction problems. AIAA 2000-4823.

### Three-Field Aeroelastic Formulation

- Farhat, C., Lesoinne, M., and Maman, N. (1995). Mixed explicit/implicit time integration of coupled aeroelastic problems: Three-field formulation, geometric conservation and distributed solution. International Journal for Numerical Methods in Fluids, 21, 807–835.

- Farhat, C., Degand, C., Koobus, B., and Lesoinne, M. (1998). Torsional springs for two-dimensional dynamic unstructured fluid meshes. Computer Methods in Applied Mechanics and Engineering, 163, 231–245.

- Farhat, C., Lesoinne, M., and Le Tallec, P. (1998). Load and motion transfer algorithms for fluid/structure interaction problems with non-matching discrete interfaces: Momentum and energy conservation, optimal discretization and application to aeroelasticity. Computer Methods in Applied Mechanics and Engineering, 157, 95–114.

- Piperno, S., Farhat, C., and Larrouturou, B. (1995). Partitioned procedures for the transient solution of coupled aeroelastic problems. Computer Methods in Applied Mechanics and Engineering, 124, 79–112.

### Material Topology Optimization

- Bendsøe, M. P. (1989). Optimal shape design as a material distribution problem. Structural Optimization, 1, 193–202.

- Rozvany, G. I. N., Zhou, M., and Birker, T. (1992). Generalized shape and layout optimization using homogenization. Structural Optimization, 4, 250–252.

- Sigmund, O. (1994). Design of material structures using topology optimization. PhD thesis, Technical University of Denmark.

- Sigmund, O., and Petersson, J. (1998). Numerical instabilities in topology optimization: A survey on procedures dealing with checkerboards, mesh-dependencies and local minima. Structural Optimization, 16, 68–75.

- Eschenauer, H. A., and Olhoff, N. (2001). Topology optimization of continuum structures: A review. Applied Mechanics Reviews, 54(4), 331–389.

### Design-Dependent Loading

- Hammer, V. B., and Olhoff, N. (2000). Topology optimization of continuum structures subjected to pressure loading. Structural and Multidisciplinary Optimization, 19, 85–92.

- Chen, B. C., and Kikuchi, N. (2001). Topology optimization with design-dependent loads. Finite Elements in Analysis and Design, 37, 57–70.

### Multiphysics Topology Optimization

- Sigmund, O. (2001). Design of multiphysics actuators using topology optimization, Part I: One-material structures. Computer Methods in Applied Mechanics and Engineering, 190, 6577–6604.

- Sigmund, O. (2001). Design of multiphysics actuators using topology optimization, Part II: Two-material structures. Computer Methods in Applied Mechanics and Engineering, 190, 6605–6627.

### Numerical Optimization

- Conn, A. R., Gould, N. I. M., and Toint, P. L. (1991). A globally convergent augmented Lagrangian algorithm for optimization with general constraints and simple bounds. SIAM Journal on Numerical Analysis, 28, 545–572.

- Byrd, R. H., Lu, P., Nocedal, J., and Zhu, C. (1995). A limited memory algorithm for bound constrained optimization. SIAM Journal on Scientific Computing, 16, 1190–1208.

### Aerodynamic and Structural Discretization

- Roe, P. L. (1981). Approximate Riemann solvers, parameter vectors, and difference schemes. Journal of Computational Physics, 43, 357–372.

- Militello, C., and Felippa, C. A. (1991). The first ANDES elements: 9-dof plate bending triangles. Computer Methods in Applied Mechanics and Engineering, 93, 217–246.

## Citation

Maute, K., and Allen, M. (2004). Conceptual design of aeroelastic structures by topology optimization. Structural and Multidisciplinary Optimization, 27, 27–42.

https://doi.org/10.1007/s00158-003-0362-z

## BibTeX

@article{maute2004conceptual,
  title   = {Conceptual Design of Aeroelastic Structures
             by Topology Optimization},
  author  = {Maute, K. and Allen, M.},
  journal = {Structural and Multidisciplinary Optimization},
  volume  = {27},
  pages   = {27--42},
  year    = {2004},
  doi     = {10.1007/s00158-003-0362-z}
}

## Critical Reading Notes

- This is an early foundational demonstration of high-fidelity density-based aeroelastic topology optimization.

- The aerodynamic solver employs nonlinear Euler equations rather than linear potential-flow aerodynamics.

- The structural model is linear, but the coupled aeroelastic problem is nonlinear.

- The optimization modifies the internal material distribution rather than the undeformed aerodynamic surface geometry.

- The fluid mesh deformation equations are explicitly included in the coupled adjoint formulation.

- The coupled adjoint is derived from the discretized governing equations and can therefore be classified as a discrete adjoint.

- The structural, aerodynamic, and mesh adjoints are solved iteratively using a staggered procedure.

- The final topology gradient may be expressed through the structural stiffness derivative, but the structural adjoint contains the complete aeroelastic coupling information.

- The sensitivity filtering and augmented Lagrangian equations presented in this note include explanatory standard formulations rather than exact transcriptions of every implementation detail.

- The authors acknowledge small constraint violations in the layered plate optimization.

- The 86.01% mass reduction in the first example is relative to an artificial initial distributed-material configuration.

- The 49.21% mass reduction in the second example applies to the internal structural design domain.

- The constant-pressure comparison is not equivalent to a fully iterated jig-shape design methodology.

- The mass-dependent lift constraint in Table 7 requires verification of its sign convention before implementation.

- The remaining intermediate-density material is interpreted by the authors as potentially useful for aerodynamic shape preservation, but no physical foam material is experimentally validated.

- The paper does not optimize flutter speed or explicitly constrain static divergence.

- The numerical examples demonstrate static aeroelastic performance optimization, not dynamic aeroelastic stability optimization.

- The optimized structural layouts should be interpreted as conceptual designs requiring subsequent engineering development.