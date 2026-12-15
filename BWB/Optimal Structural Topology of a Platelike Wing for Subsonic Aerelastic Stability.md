---
title: Optimal Structural Topology of a Platelike Wing for Subsonic Aeroelastic Stability
authors:
  - Bret Stanford
  - Philip Beran
year: 2011
journal: Journal of Aircraft
volume: 48
issue: 4
pages: 1193-1203
doi: 10.2514/1.C031185
tags:
  - AeroelasticTailoring
  - TopologyOptimization
  - Flutter
  - StaticDivergence
  - AeroelasticStability
  - SensitivityAnalysis
  - StructuralOptimization
  - ParetoOptimization
  - BendTwistCoupling
  - MDO
---

# Stanford and Beran (2011) – Optimal Structural Topology of a Platelike Wing for Subsonic Aeroelastic Stability

**DOI:** https://doi.org/10.2514/1.C031185

## TL;DR

> [!abstract] Summary
> This paper presents a gradient-based structural topology optimization framework for improving the aeroelastic stability of platelike wings operating in subsonic flow. The thickness of each structural finite element is treated as a continuous design variable, enabling the redistribution of structural stiffness and inertia throughout the wing. A reduced-order structural finite element model is coupled with a quasi-steady vortex lattice method. Flutter and static divergence boundaries are determined directly from the eigenvalues of the coupled aeroelastic Jacobian, and analytical sensitivities of the critical flight speed are computed using eigenvalue perturbation theory. A weighted-sum multiobjective optimization formulation constructs Pareto fronts between structural mass and aeroelastic stability for four wing planforms. The results demonstrate that optimized material distributions can significantly outperform uniform-thickness structures, suppress static divergence in forward-swept wings through favorable bending-torsion coupling, and improve flutter stability without increasing structural mass.

## Research Motivation

- Structural topology optimization provides substantial design freedom through the spatial distribution of material.
- Its application to aeroelastic problems remains comparatively limited because of the computational expense associated with fluid-structure coupling.
- Conventional aeroelastic tailoring generally relies on laminate orientation, structural sizing, or predefined internal structural layouts.
- Variable-thickness topology optimization enables nontraditional structural reinforcement patterns without prescribing the locations of spars, ribs, or stiffeners.
- Flutter and static divergence impose fundamental limitations on the flight envelope of flexible aircraft wings.
- Increasing structural stiffness through additional material generally increases structural mass.
- Appropriate redistribution of stiffness and inertia may improve aeroelastic stability without increasing structural mass.
- Conventional single-objective optimization does not adequately characterize the tradeoff between structural weight and aeroelastic stability.
- Changes in the allowable structural mass may lead to substantially different optimal structural layouts.

The central objective of the paper is to determine how optimal structural topology changes as the relative importance of structural mass and aeroelastic stability varies.

## Main Contributions

- Development of a variable-thickness structural topology optimization framework for aeroelastic stability.
- Coupling of a discrete Kirchhoff triangular plate model with a quasi-steady vortex lattice aerodynamic model.
- Reduced-order representation of structural dynamics using natural vibration modes.
- Direct computation of flutter boundaries through Hopf bifurcation analysis.
- Direct computation of static divergence boundaries.
- Analytical computation of critical flight speed sensitivities with respect to elemental thickness variables.
- Investigation of discontinuous design sensitivities associated with switching between flutter and divergence.
- Construction of structural mass versus aeroelastic stability Pareto fronts.
- Investigation of the influence of wing aspect ratio and sweep on optimal structural topology.
- Demonstration of topology-induced bending-torsion coupling in isotropic structural material.

## Numerical Methodology

| Component | Method |
|---|---|
| Structural solver | Finite element method |
| Structural element | Discrete Kirchhoff triangular plate element (DKT) |
| Structural formulation | Linear plate bending |
| Degrees of freedom per node | 3 |
| Mass matrix | Consistent mass matrix |
| Structural damping | Proportional viscous damping |
| Aerodynamic solver | Quasi-steady vortex lattice method |
| Aerodynamic formulation | Inviscid potential flow |
| Fluid-structure coupling | Aerodynamic force and structural displacement transfer |
| Model reduction | Structural natural vibration modes |
| Stability analysis | Coupled aeroelastic Jacobian eigenvalues |
| Flutter prediction | Direct Hopf bifurcation computation |
| Divergence prediction | Zero-eigenvalue stability boundary |
| Sensitivity analysis | Analytical eigenvalue perturbation |
| Design variables | Elemental plate thickness |
| Multiobjective formulation | Weighted-sum approach |
| Structural material | Isotropic |
| Flight regime | Subsonic |

## Structural Governing Equations

The structural equations of motion are expressed as:

$$
\mathbf{M}\ddot{\mathbf{u}}
+
\mathbf{C}\dot{\mathbf{u}}
+
\mathbf{K}\mathbf{u}
=
\mathbf{F}
$$

where:

- $\mathbf{M}$ is the consistent structural mass matrix.
- $\mathbf{C}$ is the structural damping matrix.
- $\mathbf{K}$ is the structural stiffness matrix.
- $\mathbf{u}$ is the structural displacement vector.
- $\mathbf{F}$ is the aerodynamic force vector.

The structural domain is discretized using discrete Kirchhoff triangular plate elements.

Each structural node contains three degrees of freedom:

$$
\mathbf{u}_i
=
\begin{bmatrix}
w_i & \theta_{x,i} & \theta_{y,i}
\end{bmatrix}^{T}
$$

where:

- $w_i$ is the out-of-plane displacement.
- $\theta_{x,i}$ and $\theta_{y,i}$ are nodal rotations.

The plate formulation assumes small structural deformations.

The wing is clamped along its root.

### Structural Damping

The viscous damping matrix is represented as a linear combination of the structural mass and stiffness matrices:

$$
\mathbf{C}
=
a_M\mathbf{M}
+
a_K\mathbf{K}
$$

This is commonly referred to as proportional or Rayleigh damping.

## Structural Modal Reduction

The structural displacement field is approximated using a truncated basis of natural vibration modes:

$$
\mathbf{u}
=
\boldsymbol{\Phi}\boldsymbol{\eta}
$$

where:

- $\boldsymbol{\Phi}$ is the structural modal matrix.
- $\boldsymbol{\eta}$ contains the generalized modal amplitudes.

The structural modes are obtained from the generalized eigenvalue problem:

$$
\mathbf{K}\boldsymbol{\phi}_i
=
\omega_i^2
\mathbf{M}\boldsymbol{\phi}_i
$$

Substitution into the structural equations of motion gives:

$$
\mathbf{M}_r\ddot{\boldsymbol{\eta}}
+
\mathbf{C}_r\dot{\boldsymbol{\eta}}
+
\mathbf{K}_r\boldsymbol{\eta}
=
\boldsymbol{\Phi}^{T}\mathbf{F}
$$

where:

$$
\mathbf{M}_r
=
\boldsymbol{\Phi}^{T}
\mathbf{M}
\boldsymbol{\Phi}
$$

$$
\mathbf{C}_r
=
\boldsymbol{\Phi}^{T}
\mathbf{C}
\boldsymbol{\Phi}
$$

$$
\mathbf{K}_r
=
\boldsymbol{\Phi}^{T}
\mathbf{K}
\boldsymbol{\Phi}
$$

The reduced matrices are diagonal for the chosen natural-mode basis and proportional damping formulation.

> [!important] Computational Advantage
> Modal reduction substantially decreases the dimensionality of the coupled aeroelastic stability problem. Instead of computing the eigenvalues of a system containing all structural finite element degrees of freedom, the authors analyze a relatively small system expressed in generalized modal coordinates.

## Structural Geometry Reconstruction

The aerodynamic surface geometry is reconstructed from the structural displacement field:

$$
\mathbf{z}
=
\mathbf{z}_0
+
\mathbf{P}\boldsymbol{\Phi}\boldsymbol{\eta}
$$

where:

- $\mathbf{z}_0$ is the undeformed wing geometry.
- $\mathbf{z}$ is the deformed wing geometry.
- $\mathbf{P}$ is the structural displacement extraction and interpolation matrix.

The structural surface velocity is:

$$
\dot{\mathbf{z}}
=
\mathbf{P}\boldsymbol{\Phi}
\dot{\boldsymbol{\eta}}
$$

The interpolation matrix accounts for the fixed structural boundary conditions and extracts the translational displacement components required by the aerodynamic model.

Both structural displacement and structural velocity influence the aerodynamic forces.

## Aerodynamic Modeling

The aerodynamic model is based on a quasi-steady vortex lattice method.

The wing surface is discretized into vortex rings.

The wake is represented by elongated vortex rings extending downstream from the trailing edge.

The aerodynamic governing equations are expressed as:

$$
\mathbf{A}(\mathbf{z})
\boldsymbol{\Gamma}
=
\mathbf{B}(\mathbf{z},\dot{\mathbf{z}})
$$

where:

- $\mathbf{A}$ is the aerodynamic influence coefficient matrix.
- $\boldsymbol{\Gamma}$ is the vector of vortex circulation strengths.
- $\mathbf{B}$ is the aerodynamic boundary condition vector.
- $\mathbf{z}$ is the instantaneous wing geometry.
- $\dot{\mathbf{z}}$ is the structural surface velocity.

The aerodynamic influence coefficient matrix is constructed using the Biot-Savart law.

For the influence of vortex ring $j$ on aerodynamic control point $i$:

$$
A_{ij}
=
\mathbf{v}_{ij}
\cdot
\mathbf{n}_i
$$

where:

- $\mathbf{v}_{ij}$ is the induced velocity associated with a unit-strength vortex ring.
- $\mathbf{n}_i$ is the outward surface normal at control point $i$.

The aerodynamic boundary condition imposes flow tangency:

$$
\mathbf{B}_i
=
-
\begin{bmatrix}
U\cos\alpha &
0 &
U\sin\alpha-\dot{z}_i
\end{bmatrix}
\cdot
\mathbf{n}_i
$$

where:

- $U$ is the freestream velocity.
- $\alpha$ is the angle of attack.
- $\dot{z}_i$ is the local structural deformation velocity.

The circulation distribution is obtained from:

$$
\boldsymbol{\Gamma}
=
\mathbf{A}^{-1}\mathbf{B}
$$

The aerodynamic forces are transferred to the structural finite element model through:

$$
\mathbf{F}
=
\mathbf{Q}\boldsymbol{\Gamma}
$$

where $\mathbf{Q}$ converts vortex circulation into aerodynamic pressure differences and subsequently into structural nodal forces.

## Quasi-Steady Versus Fully Unsteady Aerodynamics

The aerodynamic model incorporates instantaneous structural deformation and deformation velocity.

However, it does not explicitly model the time-dependent shedding and convection of wake vorticity.

A fully unsteady vortex lattice method would require:

- Time-dependent wake discretization.
- Periodic shedding of trailing-edge vorticity.
- Wake convection.
- Aerodynamic history effects.

The present quasi-steady formulation neglects these wake-history effects.

> [!warning] Aerodynamic Modeling Limitation
> The quasi-steady aerodynamic formulation is considered appropriate for the low-to-moderate aspect ratio wings and relatively low reduced flutter frequencies investigated. Its accuracy should not be assumed for arbitrary high-frequency, transonic, or strongly separated aeroelastic flows.

## Coupled Aeroelastic State-Space Formulation

The reduced structural equations are rewritten as a first-order dynamical system.

Define the aeroelastic state vector:

$$
\mathbf{q}
=
\begin{bmatrix}
\boldsymbol{\eta}\\
\dot{\boldsymbol{\eta}}
\end{bmatrix}
$$

The coupled equations become:

$$
\dot{\mathbf{q}}
=
\mathbf{R}(\mathbf{q},U)
$$

with:

$$
\mathbf{R}
=
\begin{bmatrix}
\dot{\boldsymbol{\eta}}\\
\mathbf{M}_r^{-1}
\left(
\boldsymbol{\Phi}^{T}\mathbf{F}
-
\mathbf{C}_r\dot{\boldsymbol{\eta}}
-
\mathbf{K}_r\boldsymbol{\eta}
\right)
\end{bmatrix}
$$

This representation provides a convenient framework for stability and sensitivity analysis.

Unlike an uncoupled structural eigenvalue problem, the aeroelastic state-space system includes the influence of aerodynamic forces on structural dynamics.

## Coupled Aeroelastic Jacobian

The aeroelastic Jacobian is defined as:

$$
\mathbf{J}
=
\frac{\partial\mathbf{R}}
{\partial\mathbf{q}}
$$

The Jacobian can be expressed in block-matrix form:

$$
\mathbf{J}
=
\begin{bmatrix}
\mathbf{0}
&
\mathbf{I}
\\
\mathbf{M}_r^{-1}
\left(
\boldsymbol{\Phi}^{T}
\frac{\partial\mathbf{F}}
{\partial\boldsymbol{\eta}}
-
\mathbf{K}_r
\right)
&
\mathbf{M}_r^{-1}
\left(
\boldsymbol{\Phi}^{T}
\frac{\partial\mathbf{F}}
{\partial\dot{\boldsymbol{\eta}}}
-
\mathbf{C}_r
\right)
\end{bmatrix}
$$

The lower-left block represents the combined structural and aerodynamic stiffness contributions.

The lower-right block represents the combined structural and aerodynamic damping contributions.

For interpretation, define:

$$
\mathbf{K}_a
=
\boldsymbol{\Phi}^{T}
\frac{\partial\mathbf{F}}
{\partial\boldsymbol{\eta}}
$$

and:

$$
\mathbf{C}_a
=
\boldsymbol{\Phi}^{T}
\frac{\partial\mathbf{F}}
{\partial\dot{\boldsymbol{\eta}}}
$$

The Jacobian becomes:

$$
\boxed{
\mathbf{J}
=
\begin{bmatrix}
\mathbf{0}
&
\mathbf{I}
\\
-\mathbf{M}_r^{-1}
(\mathbf{K}_r-\mathbf{K}_a)
&
-\mathbf{M}_r^{-1}
(\mathbf{C}_r-\mathbf{C}_a)
\end{bmatrix}
}
$$

This form explicitly illustrates the coupling between structural and aerodynamic stiffness and damping.

## Aerodynamic Force Linearization

The aerodynamic force derivative with respect to generalized structural displacement is obtained using the chain rule:

$$
\frac{\partial\mathbf{F}}
{\partial\boldsymbol{\eta}}
=
\frac{\partial\mathbf{F}}
{\partial\boldsymbol{\Gamma}}
\frac{\partial\boldsymbol{\Gamma}}
{\partial\mathbf{z}}
\frac{\partial\mathbf{z}}
{\partial\boldsymbol{\eta}}
$$

Differentiating the vortex lattice equations gives:

$$
\frac{\partial\mathbf{A}}
{\partial\mathbf{z}}
\boldsymbol{\Gamma}
+
\mathbf{A}
\frac{\partial\boldsymbol{\Gamma}}
{\partial\mathbf{z}}
=
\frac{\partial\mathbf{B}}
{\partial\mathbf{z}}
$$

Therefore:

$$
\frac{\partial\boldsymbol{\Gamma}}
{\partial\mathbf{z}}
=
\mathbf{A}^{-1}
\left(
\frac{\partial\mathbf{B}}
{\partial\mathbf{z}}
-
\frac{\partial\mathbf{A}}
{\partial\mathbf{z}}
\boldsymbol{\Gamma}
\right)
$$

The resulting aerodynamic force derivative is:

$$
\boxed{
\frac{\partial\mathbf{F}}
{\partial\boldsymbol{\eta}}
=
\mathbf{Q}\mathbf{A}^{-1}
\left(
\frac{\partial\mathbf{B}}
{\partial\mathbf{z}}
-
\frac{\partial\mathbf{A}}
{\partial\mathbf{z}}
\boldsymbol{\Gamma}
\right)
\mathbf{P}\boldsymbol{\Phi}
}
$$

Similarly, the aerodynamic force derivative with respect to generalized structural velocity is:

$$
\boxed{
\frac{\partial\mathbf{F}}
{\partial\dot{\boldsymbol{\eta}}}
=
\mathbf{Q}\mathbf{A}^{-1}
\frac{\partial\mathbf{B}}
{\partial\dot{\mathbf{z}}}
\mathbf{P}\boldsymbol{\Phi}
}
$$

The aerodynamic influence coefficient matrix depends on the wing geometry but not directly on its deformation velocity.

The derivatives of the aerodynamic influence coefficients are computed by differentiating the Biot-Savart law and the geometric expressions for surface normals.

> [!important] Methodological Contribution
> The aerodynamic contribution to the coupled aeroelastic Jacobian is obtained through analytical differentiation of the aerodynamic governing equations. This avoids the need to approximate the entire coupled Jacobian using finite differences of the aeroelastic residual.

## Aeroelastic Stability Analysis

The stability of the coupled dynamical system is determined from the eigenvalues of the aeroelastic Jacobian:

$$
\mathbf{J}\mathbf{v}_i
=
\lambda_i\mathbf{v}_i
$$

The eigenvalues are generally complex:

$$
\lambda_i
=
\sigma_i+i\omega_i
$$

where:

- $\sigma_i$ is the modal growth or decay rate.
- $\omega_i$ is the modal oscillation frequency.

The linearized aeroelastic system is asymptotically stable if:

$$
\operatorname{Re}(\lambda_i)<0
\qquad
\forall i
$$

An instability occurs when an eigenvalue crosses into the right half of the complex plane.

Two instability mechanisms are investigated:

1. Dynamic flutter.
2. Static divergence.

## Flutter Instability

Flutter is associated with a complex-conjugate pair of aeroelastic eigenvalues crossing the imaginary axis.

At the flutter boundary:

$$
\lambda_f
=
\pm i\omega_f
$$

such that:

$$
\operatorname{Re}(\lambda_f)=0
$$

and:

$$
\operatorname{Im}(\lambda_f)\neq0
$$

The corresponding freestream velocity is the flutter speed:

$$
U=U_f
$$

The flutter boundary is interpreted as a Hopf bifurcation of the aeroelastic dynamical system.

Above the flutter boundary, the linearized model predicts exponentially growing oscillations.

Because structural geometric nonlinearities are neglected, the present model cannot predict the nonlinear mechanisms that may arrest this growth and produce finite-amplitude limit-cycle oscillations.

## Static Divergence

Static divergence occurs when a real aeroelastic eigenvalue crosses the origin.

At the divergence boundary:

$$
\lambda_d=0
$$

The corresponding freestream velocity is:

$$
U=U_d
$$

The effective structural stiffness becomes singular:

$$
\det
\left(
\mathbf{K}_r-\mathbf{K}_a
\right)
=
0
$$

Static divergence represents a loss of static aeroelastic equilibrium stability rather than an oscillatory instability.

Forward-swept wings are particularly susceptible to divergence because upward bending can induce an increase in local angle of attack.

This increases aerodynamic loading, which further increases structural deformation.

## Critical Aeroelastic Stability Speed

The critical flight speed is defined as the lowest velocity at which an aeroelastic instability occurs:

$$
\boxed{
U_{\mathrm{crit}}
=
\min(U_f,U_d)
}
$$

More generally, the critical speed corresponds to the first crossing of any aeroelastic eigenvalue into the unstable region.

> [!important] Flutter Versus Divergence
> Maximizing flutter speed alone does not necessarily maximize the allowable flight envelope. Structural modifications that improve flutter stability may cause static divergence to become the governing instability. The optimization must therefore account for both mechanisms.

## Direct Computation of Flutter Boundaries

The authors discuss three possible approaches for locating flutter boundaries.

### Approach I: Time-Marching Analysis

The aeroelastic equations are integrated in time at progressively increasing flight velocities.

Flutter is identified when the structural response becomes unstable.

Disadvantages include:

- High computational expense.
- Repeated transient simulations.
- Difficulty locating the exact flutter boundary.
- Slow convergence near neutral stability.

### Approach II: Eigenvalue Tracking

The eigenvalues of the aeroelastic Jacobian are evaluated at progressively increasing flight speeds.

The critical eigenvalue is monitored until its real part changes sign.

A bracketing procedure subsequently locates the stability boundary.

This is more efficient than repeated time-domain simulations but still requires multiple eigenvalue evaluations.

### Approach III: Direct Hopf Bifurcation Analysis

The authors employ a direct method to solve for the critical flutter speed and frequency simultaneously.

At the flutter boundary:

$$
\mathbf{J}(U_f)\mathbf{v}
=
i\omega_f\mathbf{v}
$$

Express the complex eigenvector as:

$$
\mathbf{v}
=
\mathbf{v}_R+i\mathbf{v}_I
$$

Separating real and imaginary components gives:

$$
\mathbf{J}(U_f)\mathbf{v}_R
+
\omega_f\mathbf{v}_I
=
0
$$

$$
\mathbf{J}(U_f)\mathbf{v}_I
-
\omega_f\mathbf{v}_R
=
0
$$

Additional normalization and phase conditions are required to remove the arbitrary magnitude and phase of the eigenvector.

One possible representation is:

$$
\mathbf{s}^{T}\mathbf{v}_R=1
$$

$$
\mathbf{s}^{T}\mathbf{v}_I=0
$$

The resulting augmented nonlinear system is solved using Newton iterations.

The unknowns are:

- Real component of the critical eigenvector.
- Imaginary component of the critical eigenvector.
- Flutter frequency.
- Flutter speed.

The authors first obtain a coarse estimate using eigenvalue tracking.

The direct method then refines this estimate to high numerical accuracy, typically within ten iterations.

## Analytical Sensitivity Analysis

The structural optimization requires derivatives of the critical flight speed with respect to a potentially large number of elemental thickness variables.

Let:

$$
\mathbf{h}
=
\begin{bmatrix}
h_1 & h_2 & \cdots & h_{n_e}
\end{bmatrix}^{T}
$$

represent the structural design variables.

The coupled aeroelastic eigenproblem is:

$$
\mathbf{J}(\mathbf{h},U)\mathbf{v}
=
\lambda\mathbf{v}
$$

Define the left eigenvector $\mathbf{w}$ such that:

$$
\mathbf{w}^{H}\mathbf{J}
=
\lambda\mathbf{w}^{H}
$$

where $H$ denotes the conjugate transpose.

For a simple eigenvalue, the eigenvalue sensitivity with respect to a parameter $p$ is:

$$
\boxed{
\frac{\partial\lambda}{\partial p}
=
\frac{
\mathbf{w}^{H}
\frac{\partial\mathbf{J}}{\partial p}
\mathbf{v}
}{
\mathbf{w}^{H}\mathbf{v}
}
}
$$

This expression applies to both structural design variables and freestream velocity.

Consequently:

$$
\frac{\partial\lambda}{\partial h_i}
=
\frac{
\mathbf{w}^{H}
\frac{\partial\mathbf{J}}{\partial h_i}
\mathbf{v}
}{
\mathbf{w}^{H}\mathbf{v}
}
$$

and:

$$
\frac{\partial\lambda}{\partial U}
=
\frac{
\mathbf{w}^{H}
\frac{\partial\mathbf{J}}{\partial U}
\mathbf{v}
}{
\mathbf{w}^{H}\mathbf{v}
}
$$

## Critical Flight Speed Sensitivity

At the aeroelastic stability boundary:

$$
\operatorname{Re}
\left[
\lambda(\mathbf{h},U_{\mathrm{crit}})
\right]
=
0
$$

Differentiating this condition with respect to an elemental thickness variable gives:

$$
\operatorname{Re}
\left(
\frac{\partial\lambda}{\partial h_i}
\right)
+
\operatorname{Re}
\left(
\frac{\partial\lambda}{\partial U}
\right)
\frac{\partial U_{\mathrm{crit}}}
{\partial h_i}
=
0
$$

Rearranging:

$$
\boxed{
\frac{\partial U_{\mathrm{crit}}}
{\partial h_i}
=
-
\frac{
\operatorname{Re}
\left(
\frac{\partial\lambda}{\partial h_i}
\right)
}{
\operatorname{Re}
\left(
\frac{\partial\lambda}{\partial U}
\right)
}
}
$$

Substitution of the eigenvalue sensitivity expressions gives:

$$
\boxed{
\frac{\partial U_{\mathrm{crit}}}
{\partial h_i}
=
-
\frac{
\operatorname{Re}
\left(
\frac{
\mathbf{w}^{H}
\frac{\partial\mathbf{J}}{\partial h_i}
\mathbf{v}
}{
\mathbf{w}^{H}\mathbf{v}
}
\right)
}{
\operatorname{Re}
\left(
\frac{
\mathbf{w}^{H}
\frac{\partial\mathbf{J}}{\partial U}
\mathbf{v}
}{
\mathbf{w}^{H}\mathbf{v}
}
\right)
}
}
$$

This expression assumes a simple critical eigenvalue and a nonzero crossing rate with respect to flight speed.

> [!important] Principal Sensitivity Result
> The critical flight speed gradient is obtained directly from the coupled aeroelastic eigenproblem. The optimization does not rely on maximizing an uncoupled structural natural frequency as a surrogate for flutter stability.

## Dependence of the Aeroelastic Jacobian on Structural Design

Changes in elemental thickness modify several components of the coupled aeroelastic system:

- Structural stiffness matrix.
- Structural mass matrix.
- Structural damping matrix.
- Structural natural frequencies.
- Structural vibration mode shapes.
- Reduced structural matrices.
- Generalized aerodynamic forces.

Consequently:

$$
\mathbf{J}
=
\mathbf{J}
\left(
\mathbf{M}_r,
\mathbf{C}_r,
\mathbf{K}_r,
\boldsymbol{\Phi},
U
\right)
$$

The structural modal basis must be updated as the material distribution evolves.

Neglecting changes in the structural mode shapes would generally omit contributions to the coupled aeroelastic sensitivities.

### Structural Eigenvalue Sensitivities

For a mass-normalized structural eigenvector:

$$
\boldsymbol{\phi}_i^{T}
\mathbf{M}
\boldsymbol{\phi}_i
=
1
$$

the structural eigenvalue sensitivity is:

$$
\frac{\partial\omega_i^2}
{\partial h_j}
=
\boldsymbol{\phi}_i^{T}
\left(
\frac{\partial\mathbf{K}}{\partial h_j}
-
\omega_i^2
\frac{\partial\mathbf{M}}{\partial h_j}
\right)
\boldsymbol{\phi}_i
$$

This is one component of the broader coupled aeroelastic sensitivity calculation.

## Structural Topology Parameterization

The thickness of each finite element is independently parameterized:

$$
h_{\min}
\leq
h_i
\leq
h_{\max}
$$

where:

- $h_{\min}$ is the minimum allowable plate thickness.
- $h_{\max}$ is the maximum allowable plate thickness.

The structural material remains isotropic throughout the design domain.

The optimizer modifies the local structural stiffness and inertia by redistributing material through thickness variations.

This differs from conventional density-based topology optimization, where material existence is represented by an artificial density variable.

The present formulation can be interpreted as a variable-thickness sheet topology optimization problem.

Regions of relatively high thickness form structural reinforcement features.

Regions of minimum thickness represent lightly reinforced portions of the underlying plate.

## Thickness Dependence of Structural Stiffness

For a homogeneous isotropic plate, the bending rigidity is:

$$
D
=
\frac{Eh^3}
{12(1-\nu^2)}
$$

where:

- $E$ is Young's modulus.
- $\nu$ is Poisson's ratio.
- $h$ is the plate thickness.

Therefore:

$$
D\propto h^3
$$

The corresponding areal mass is:

$$
m_A=\rho_s h
$$

such that:

$$
m_A\propto h
$$

For a fixed element geometry:

$$
\mathbf{K}_e\propto h_e^3
$$

while the translational inertia contribution scales approximately linearly with thickness.

The bending rigidity sensitivity is:

$$
\frac{\partial D}{\partial h}
=
\frac{Eh^2}
{4(1-\nu^2)}
$$

> [!note] Physical Interpretation
> Increasing plate thickness produces a disproportionately large increase in bending stiffness relative to translational mass. Concentrating material in selected regions can therefore produce more favorable structural dynamics than distributing the same material uniformly throughout the wing.

Unlike SIMP penalization, the cubic bending-stiffness dependence arises naturally from plate mechanics.

## Structural Volume and Mass

The structural volume is:

$$
V_s
=
\sum_{i=1}^{n_e}
A_i h_i
$$

where $A_i$ is the area of structural element $i$.

For a homogeneous material:

$$
m_s
=
\rho_s
\sum_{i=1}^{n_e}
A_i h_i
$$

The volume fraction can be normalized using the allowable thickness range:

$$
\bar{V}
=
\frac{
\sum_{i=1}^{n_e}
A_i(h_i-h_{\min})
}{
\sum_{i=1}^{n_e}
A_i(h_{\max}-h_{\min})
}
$$

The resulting normalized design metric satisfies:

$$
0\leq\bar{V}\leq1
$$

A volume fraction of zero corresponds to the minimum-thickness plate, rather than a physically massless structure.

The normalized volume sensitivity is:

$$
\frac{\partial\bar{V}}{\partial h_i}
=
\frac{A_i}{
\sum_{j=1}^{n_e}
A_j(h_{\max}-h_{\min})
}
$$

For constant material density, minimizing structural volume is equivalent to minimizing structural mass.

## Multiobjective Optimization Formulation

The authors investigate two competing objectives:

1. Maximization of critical aeroelastic stability speed.
2. Minimization of structural volume.

The multiobjective optimization problem is conceptually expressed as:

$$
\begin{aligned}
\max_{\mathbf{h}}\quad
& U_{\mathrm{crit}}(\mathbf{h})\\
\min_{\mathbf{h}}\quad
& \bar{V}(\mathbf{h})\\
\text{subject to}\quad
& h_{\min}\leq h_i\leq h_{\max}
\end{aligned}
$$

A weighted-sum formulation combines the two objectives into a scalar optimization problem.

An equivalent representation, using a normalized critical velocity, is:

$$
\boxed{
\min_{\mathbf{h}}
\quad
J(\mathbf{h})
=
(1-w)\bar{V}(\mathbf{h})
-
w
\frac{
U_{\mathrm{crit}}(\mathbf{h})
}{
U_{\mathrm{ref}}
}
}
$$

where:

- $w$ is the objective weighting parameter.
- $U_{\mathrm{ref}}$ is a reference velocity used for normalization.

The weighting parameter satisfies:

$$
0\leq w\leq1
$$

### Weighting Parameter Interpretation

| Weight | Optimization emphasis |
|---|---|
| $w=0$ | Minimum structural volume |
| Small $w$ | Lightweight structural design |
| Intermediate $w$ | Compromise between mass and stability |
| Large $w$ | High aeroelastic stability speed |
| $w=1$ | Maximum critical aeroelastic stability speed |

The objective gradient is:

$$
\frac{\partial J}{\partial h_i}
=
(1-w)
\frac{\partial\bar{V}}{\partial h_i}
-
\frac{w}{U_{\mathrm{ref}}}
\frac{\partial U_{\mathrm{crit}}}{\partial h_i}
$$

A series of optimization problems is solved using different values of the weighting parameter.

The resulting designs approximate the Pareto front between structural mass and aeroelastic stability.

## Pareto Optimality

A structural design is Pareto optimal if neither objective can be improved without degrading the other.

A design is dominated if another design simultaneously provides:

- Lower structural mass.
- Higher critical aeroelastic stability speed.

The Pareto front illustrates how the optimal structural layout changes as the required compromise between these objectives changes.

> [!warning] Weighted-Sum Limitation
> Weighted-sum optimization does not guarantee recovery of every Pareto-optimal solution in a nonconvex objective space. The local gradient-based optimization also does not guarantee global optimality. The forward-swept wing results explicitly contain dominated solutions.

## Optimization Workflow

1. Initialize the elemental thickness distribution.
2. Assemble the structural mass and stiffness matrices.
3. Solve the structural natural vibration eigenproblem.
4. Construct the reduced-order structural model.
5. Assemble the aerodynamic influence coefficient matrix.
6. Evaluate the aerodynamic force derivatives.
7. Construct the coupled aeroelastic Jacobian.
8. Identify the critical aeroelastic instability.
9. Compute the critical flight speed.
10. Evaluate analytical critical-speed sensitivities.
11. Compute the structural volume and its sensitivities.
12. Assemble the weighted objective and its gradient.
13. Update the elemental thickness variables.
14. Repeat until convergence.
15. Repeat the optimization for different objective weights.

The complete procedure is repeated for different wing planforms.

## Switching Between Flutter and Divergence

One of the principal numerical challenges investigated in the paper is switching between competing aeroelastic instability mechanisms.

The critical speed is:

$$
U_{\mathrm{crit}}
=
\min(U_f,U_d)
$$

If flutter governs:

$$
U_f<U_d
$$

then:

$$
\frac{\partial U_{\mathrm{crit}}}
{\partial h_i}
=
\frac{\partial U_f}
{\partial h_i}
$$

If static divergence governs:

$$
U_d<U_f
$$

then:

$$
\frac{\partial U_{\mathrm{crit}}}
{\partial h_i}
=
\frac{\partial U_d}
{\partial h_i}
$$

At a switching point:

$$
U_f=U_d
$$

the critical-speed function may not be differentiable.

The flutter and divergence gradients are generally different:

$$
\nabla_{\mathbf{h}}U_f
\neq
\nabla_{\mathbf{h}}U_d
$$

Consequently, the active objective gradient can change abruptly during optimization.

### Consequences for Gradient-Based Optimization

- Oscillation between competing instability mechanisms.
- Abrupt changes in the objective gradient.
- Reduced convergence rate.
- Difficulty locating local optima.
- Potential convergence to dominated designs.
- Sensitivity to the optimization starting point.

Figure 4 illustrates repeated switching between flutter and static divergence during optimization.

Despite these switches, both instability speeds gradually increase.

> [!important] Mathematical Distinction
> When the individual flutter and divergence branches are continuous, their minimum is also continuous. The difficulty is generally a nonsmooth critical-speed function with discontinuous gradients, rather than necessarily a discontinuous critical-speed value.

## Flutter and Divergence Sensitivity Distributions

Figure 5 presents the sensitivity of flutter and divergence speeds with respect to the thickness of each structural finite element for the baseline uniform-thickness wing.

The two gradient fields exhibit different spatial distributions.

This indicates that the structural reinforcement most beneficial for flutter suppression is not necessarily the same as that required for divergence suppression.

Nevertheless, sufficient similarities exist between the two sensitivity distributions to permit simultaneous improvement of both instability speeds.

The optimizer exploits these similarities while switching between the governing instability mechanisms.

## Aeroelastic Model Validation

The aeroelastic analysis is compared against the numerical and experimental results of Attar and Dowell.

The reference configuration is a partially clamped Lucite delta wing.

The comparison investigates the variation of coupled aeroelastic eigenvalues with freestream velocity.

Figure 1 presents the comparison between the present quasi-steady aerodynamic model and the reference numerical results.

The instability mechanism is reproduced through the interaction of the first two relevant structural vibration modes.

The authors acknowledge differences associated with the simplified aerodynamic formulation.

The comparison is considered sufficient to justify the use of the quasi-steady model for the subsequent topology optimization studies.

The reduced flutter frequency of the validation configuration is approximately:

$$
k_f\approx0.33
$$

This relatively low reduced frequency supports the use of the quasi-steady approximation for the investigated class of problems.

## Test Configurations

Four wing planforms are investigated.

| Configuration | Planform |
|---|---|
| Case A | Lower-aspect-ratio rectangular wing |
| Case B | Higher-aspect-ratio rectangular wing |
| Case C | Forward-swept wing |
| Case D | Backward-swept wing |

The wings have a constant chord and are clamped along the root.

The reference root chord is:

$$
c=0.3\ \mathrm{m}
$$

The taper ratio is unity.

Case A has an aspect ratio of two, based on the full mirrored wing.

Flow symmetry is assumed across the clamped boundary.

Most optimization results are obtained at zero angle of attack.

A small nonzero angle of attack is subsequently used to investigate the static bending-torsion coupling of selected forward-swept designs.

Figure 2 illustrates the four wing planforms.

## Results I: Lower-Aspect-Ratio Rectangular Wing (Case A)

The first optimization study considers an unswept rectangular wing.

The baseline structure has a uniform thickness of:

$$
h_0=1\ \mathrm{mm}
$$

The baseline instability is associated with flutter.

The flutter mechanism involves interaction between the first two relevant aeroelastic modes.

### Aeroelastic Eigenvalue Evolution

Figure 3 compares the aeroelastic eigenvalues of the baseline and optimized structures as functions of freestream velocity.

The baseline structure becomes unstable through flutter.

Structural optimization modifies the coupled aeroelastic eigenvalue trajectories and delays the onset of instability.

As the flutter speed increases, static divergence can become competitive with flutter.

### Optimization Convergence

Figure 4 presents:

- Flutter and divergence speeds during optimization.
- The location of the aeroelastic eigenvalues at the critical flight speed.
- Repeated switching between flutter and divergence.
- Gradual improvement of both instability boundaries.

The optimization demonstrates that maximizing the governing instability speed can produce a structure for which the flutter and divergence boundaries become closely spaced.

### Optimal Structural Layouts

Figure 6 presents the Pareto front and corresponding optimal thickness distributions.

As the emphasis shifts from stability maximization toward structural mass minimization:

- The size of high-thickness regions decreases.
- Broad reinforcement regions evolve into narrower structural members.
- Riblike and battenlike features emerge.
- Extremely lightweight designs concentrate material in selected regions.

The optimized variable-thickness structures substantially outperform uniform-thickness plates.

## Case A: Quantitative Comparison

A representative optimized structure and uniform-thickness plate are compared at the same normalized structural volume fraction:

$$
\bar{V}=0.579
$$

| Parameter | Uniform plate | Optimized plate |
|---|---:|---:|
| Volume fraction | 0.579 | 0.579 |
| Flutter speed | 54.3 m/s | 73.6 m/s |
| Test flow velocity | 62 m/s | 62 m/s |
| Dynamic response | Unstable | Stable |

The flutter speed improvement is:

$$
\frac{73.6-54.3}{54.3}
\times100
=
35.5\%
$$

> [!success] Principal Quantitative Result
> At the same structural volume fraction, topology optimization increases the flutter speed from 54.3 m/s to 73.6 m/s, corresponding to an approximately 35.5% improvement without increasing structural mass.

## Time-Domain Verification

The authors verify the predicted stability boundaries through direct time integration of the reduced aeroelastic equations.

The selected flow velocity is:

$$
U=62\ \mathrm{m/s}
$$

This lies between the flutter speeds of the uniform and optimized structures:

$$
54.3<62<73.6
$$

For the uniform-thickness plate:

$$
U>U_f
$$

The modal amplitudes grow with time, indicating aeroelastic instability.

For the optimized plate:

$$
U<U_f
$$

The modal amplitudes decay toward the equilibrium solution.

Figure 8 compares the transient responses of the two structures.

The results provide independent time-domain confirmation of the eigenvalue-based stability predictions.

## Influence of Structural Natural Frequencies

Figure 7 presents the uncoupled structural natural frequencies of optimized designs along the Case A Pareto front.

A conventional flutter suppression strategy involves increasing the separation between the first two structural natural frequencies.

The corresponding frequency ratio can be expressed as:

$$
r_{\omega}
=
\frac{\omega_2}{\omega_1}
$$

Increasing this ratio can delay interactions between bending and torsional vibration modes.

The authors observe that some optimized lightweight designs exploit this mechanism.

However, the frequency ratio does not consistently correlate with flutter speed over the entire Pareto front.

For example, the design with a volume fraction of 0.579 has a relatively high frequency ratio despite having a lower flutter speed than some heavier optimized designs.

> [!important] Limitations of Structural Eigenvalue Surrogates
> Increasing the separation between structural natural frequencies may improve flutter stability, but this relationship is not universally monotonic. The coupled aeroelastic stability boundary also depends on structural mode shapes and generalized aerodynamic forces. Direct flutter optimization can therefore produce substantially different structural layouts from frequency-based optimization.

## Results II: Higher-Aspect-Ratio Rectangular Wing (Case B)

The second configuration investigates the influence of increasing wing aspect ratio.

Figure 9 presents the structural volume versus critical stability speed Pareto front and corresponding optimal thickness distributions.

The optimized designs again outperform uniform-thickness plates.

The optimal topology changes substantially with the relative emphasis placed on structural weight.

### Lightweight Structural Designs

At the lightweight end of the Pareto front, the optimizer introduces localized high-thickness regions near the wingtip.

One reported design has:

$$
\bar{V}=0.011
$$

and exploits a localized tip-mass-like feature.

This represents a classical aeroelastic design mechanism in which localized inertia modifies the structural vibration characteristics and their interaction with aerodynamic forces.

### Physical Interpretation

The optimal structure does not necessarily maximize structural stiffness everywhere.

Instead, the optimizer exploits the spatial distribution of:

- Structural inertia.
- Bending stiffness.
- Torsional stiffness.
- Modal coupling.
- Generalized aerodynamic loading.

Localized material concentrations may therefore improve flutter performance even when they contribute relatively little to global structural stiffness.

## Results III: Forward-Swept Wing (Case C)

The third configuration investigates the aeroelastic behavior of a forward-swept wing.

Forward sweep introduces unfavorable static bending-torsion coupling.

When the wing bends upward, it tends to develop nose-up twist.

This increases the local effective angle of attack and aerodynamic loading.

The resulting positive feedback can lead to static divergence.

### Natural Wash-In Mechanism

The instability mechanism can be summarized as:

$$
\text{Upward bending}
\rightarrow
\text{Nose-up twist}
\rightarrow
\text{Increased aerodynamic loading}
\rightarrow
\text{Additional upward bending}
$$

This mechanism makes divergence particularly important for forward-swept wing configurations.

### Topology-Induced Aeroelastic Tailoring

The optimized structures introduce diagonal reinforcement patterns that modify the bending-torsion coupling.

The dominant reinforcement extends approximately from the leading-edge region near the wingtip toward the trailing-edge region farther inboard.

The resulting material distribution counteracts the natural wash-in tendency of the forward-swept wing.

Figure 10 illustrates the Pareto front and optimized thickness distributions.

For the uniform-thickness structures, static divergence is the governing instability.

For many optimized structures, flutter becomes the governing instability instead.

This indicates that topology optimization has successfully increased the divergence boundary relative to the flutter boundary.

> [!important] Aeroelastic Tailoring With Isotropic Material
> Favorable bending-torsion coupling does not require anisotropic composite laminates. Appropriate geometric redistribution of isotropic structural material can also generate effective structural coupling that counteracts unfavorable aeroelastic deformation.

## Static Bending-Torsion Coupling Verification

The authors compare an optimized forward-swept wing with a uniform-thickness wing having the same normalized structural volume fraction:

$$
\bar{V}=0.437
$$

Both configurations are subjected to a small nonzero angle of attack.

The static deformation is evaluated as a function of flight speed.

Figure 11 presents:

- Wingtip vertical displacement.
- Wingtip twist.
- Twist at an inboard spanwise station.
- Differences between the optimized and uniform structures.

### Uniform-Thickness Wing

The uniform wing exhibits:

- Increasing upward bending.
- Increasing nose-up twist.
- Positive aerodynamic load feedback.
- Rapid growth in deformation near the divergence boundary.

### Optimized Wing

The optimized wing exhibits:

- Nearly decoupled wingtip bending and twisting.
- Reduced nose-up twist.
- Washout at an inboard spanwise station.
- More favorable aerodynamic load redistribution.

The inboard spanwise location is:

$$
\frac{2y}{b}=0.2
$$

where $b$ is the full wingspan.

The induced washout reduces local aerodynamic loading.

The optimized structure still eventually experiences divergence, at approximately:

$$
U_d=27\ \mathrm{m/s}
$$

However, the instability is associated primarily with excessive bending rather than the strong bending-induced wash-in observed in the uniform-thickness wing.

## Nonoptimal Solutions for the Forward-Swept Wing

The forward-swept wing presents a more difficult optimization problem because of the competition between flutter and divergence.

The authors identify two relatively heavy designs with normalized volume fractions:

$$
\bar{V}=0.702
$$

and:

$$
\bar{V}=0.834
$$

Both are dominated by a lighter design with:

$$
\bar{V}=0.587
$$

The lighter design has a higher critical flight speed.

The two heavier designs are therefore not Pareto optimal.

The authors attribute this behavior to the complicated and nonsmooth nature of the objective landscape.

> [!warning] Optimization Robustness
> The forward-swept results demonstrate that a gradient-based weighted-sum optimization can fail to identify Pareto-optimal solutions when competing aeroelastic instability mechanisms create a difficult design landscape. The computed Pareto front should be interpreted as a numerical approximation rather than a globally verified front.

## Results IV: Backward-Swept Wing (Case D)

The fourth configuration investigates a backward-swept wing.

Unlike forward sweep, backward sweep naturally produces favorable static aeroelastic coupling.

Upward bending tends to induce nose-down twist.

This decreases the effective local angle of attack and reduces aerodynamic loading.

### Natural Washout Mechanism

$$
\text{Upward bending}
\rightarrow
\text{Nose-down twist}
\rightarrow
\text{Reduced aerodynamic loading}
$$

This provides a stabilizing feedback mechanism.

None of the investigated backward-swept designs exhibit static divergence as the governing instability.

Flutter therefore determines the critical stability speed.

Figure 12 presents the corresponding Pareto front and optimized thickness distributions.

The optimal structural layouts are broadly similar to those obtained for the higher-aspect-ratio unswept wing.

However, the lightweight backward-swept designs rely less strongly on localized tip-mass features.

The uniform backward-swept plates exhibit slightly lower flutter speeds than the corresponding unswept plates.

The results illustrate that a wing planform favorable for static aeroelastic stability is not necessarily optimal for dynamic aeroelastic stability.

## Comparison of Wing Planforms

| Configuration | Principal stability considerations | Optimized structural mechanism |
|---|---|---|
| Case A: Lower-AR rectangular | Flutter and competing divergence | Redistribution of stiffness and inertia |
| Case B: Higher-AR rectangular | Flutter | Structural reinforcement and localized inertia |
| Case C: Forward swept | Strong susceptibility to divergence | Diagonal reinforcement and induced washout |
| Case D: Backward swept | Flutter | Reinforcement exploiting naturally favorable static coupling |

## Important Physical Insights

### 1. Aeroelastic Stability Depends on Material Distribution

Structural mass alone does not determine aeroelastic stability.

Two structures with identical mass can have substantially different flutter speeds.

The spatial distributions of stiffness and inertia determine the structural vibration modes and their interactions with aerodynamic forces.

The Case A comparison demonstrates this directly through a 35.5% improvement in flutter speed at equal structural volume.

### 2. Topology Optimization Can Generate Aeroelastic Coupling

The structural material is isotropic.

Nevertheless, the optimized structural geometry produces effective bending-torsion coupling.

An equivalent generalized structural stiffness relationship can be written as:

$$
\begin{bmatrix}
M_b\\
T
\end{bmatrix}
=
\begin{bmatrix}
K_{bb} & K_{bt}\\
K_{tb} & K_{tt}
\end{bmatrix}
\begin{bmatrix}
\kappa\\
\theta'
\end{bmatrix}
$$

where:

- $M_b$ is the bending moment.
- $T$ is the torsional moment.
- $\kappa$ is the bending curvature.
- $\theta'$ is the twist rate.
- $K_{bt}$ and $K_{tb}$ represent effective bending-torsion coupling.

These coupling terms can arise from the structural layout rather than from material anisotropy.

### 3. Flutter Suppression Is Not Equivalent to Stiffness Maximization

The optimizer may improve flutter stability by:

- Increasing torsional stiffness.
- Redistributing bending stiffness.
- Modifying structural inertia.
- Changing vibration mode shapes.
- Separating natural frequencies.
- Altering generalized aerodynamic coupling.

A conventional compliance-minimizing topology is therefore not necessarily optimal for flutter suppression.

### 4. Localized Mass Can Be Beneficial

The lightweight Case B designs demonstrate that localized material concentrations near the wingtip can improve aeroelastic stability.

This mechanism resembles classical mass-balancing strategies.

The result emphasizes that material may be valuable because of its inertia contribution rather than solely because of its stiffness contribution.

### 5. Wing Sweep Strongly Influences Static Aeroelastic Behavior

Forward sweep tends to produce bending-induced wash-in.

Backward sweep tends to produce bending-induced washout.

The optimal topology can either counteract or exploit these natural aeroelastic tendencies.

### 6. Optimal Structural Topology Depends on the Design Objective

Heavy designs generally exhibit larger reinforced regions.

Lightweight designs exhibit narrower structural members and localized material concentrations.

A single optimized topology cannot be assumed to remain optimal over the entire structural mass versus stability tradeoff.

### 7. Structural Frequency Separation Is an Imperfect Flutter Surrogate

Increasing the separation between structural natural frequencies is beneficial for some designs.

However, the relationship is not universally valid.

Direct coupled aeroelastic optimization accounts for additional mechanisms that structural frequency optimization alone cannot capture.

## Comparison With De Leon et al. (2012)

| Feature | Stanford and Beran (2011) | De Leon et al. (2012) |
|---|---|---|
| Structural material | Isotropic | Laminated composite |
| Primary design variables | Elemental thickness | Fiber orientation and pseudo-density |
| Structural model | DKT plate elements | FSDT shell elements |
| Aerodynamic model | Quasi-steady VLM | ZONA 6 |
| Aeroelastic stability | Coupled Jacobian eigenvalues | ZAERO g-method |
| Flutter optimization | Direct critical-speed optimization | Structural eigenvalue-based optimization |
| Flutter sensitivities | Analytical eigenvalue perturbation | Finite differences with respect to structural eigenvalues in AOMFD |
| Structural eigenvalue sensitivities | Analytical | Analytical |
| Static divergence | Explicitly considered | Not a principal optimization metric |
| Multiobjective analysis | Mass-stability Pareto fronts | Sequential fiber and topology optimization |
| Bending-torsion coupling | Structural geometry | Material anisotropy and topology |
| Topology parameterization | Variable thickness | Density-based SIMP |
| Main numerical challenge | Flutter-divergence switching | Structural eigenvalue and flutter-mode switching |

> [!note] Methodological Distinction
> Stanford and Beran directly differentiate the coupled aeroelastic stability boundary. De Leon et al. primarily optimize structural eigenvalues selected according to their influence on flutter. The former is more directly aligned with the physical aeroelastic objective, whereas the latter reduces the computational expense of repeated coupled sensitivity calculations.

## Limitations

### Aerodynamic Modeling

- Inviscid aerodynamic formulation.
- Quasi-steady wake representation.
- No explicit time-dependent wake shedding.
- No aerodynamic wake-history effects.
- No viscous aerodynamic effects.
- No transonic shock-wave modeling.
- No flow separation modeling.
- Applicability primarily to the investigated subsonic configurations.

### Structural Modeling

- Linear plate mechanics.
- Small structural deformation assumptions.
- Simplified platelike wing geometry.
- No explicit three-dimensional wing-box structure.
- No detailed modeling of skins, spars, ribs, or joints.
- No composite material anisotropy.
- No geometric nonlinearities.

### Optimization Formulation

- Continuous thickness design variables rather than a fully discrete material-void topology.
- No explicit stress constraints.
- No explicit structural buckling constraints.
- No detailed manufacturing constraints.
- No explicit fatigue constraints.
- No explicit gust-load constraints.
- No simultaneous aerodynamic shape optimization.
- Local gradient-based optimization.
- No guarantee of global Pareto optimality.
- Nonsmooth critical-speed objective when instability mechanisms switch.

### Aeroelastic Stability Analysis

- Reduced-order structural modal representation.
- Primarily zero-angle-of-attack stability optimization.
- No nonlinear post-flutter response prediction.
- No limit-cycle oscillation optimization.
- Potential difficulty with repeated or defective aeroelastic eigenvalues.
- Critical-speed sensitivity expressions require an appropriately regular stability crossing.

## Future Research Directions Identified by the Authors

### Geometrically Nonlinear Structural Modeling

The authors propose incorporating structural geometric nonlinearities to investigate:

- Moderate angles of attack.
- Nonlinear static aeroelastic deformation.
- Changes in flutter and divergence boundaries.
- Nonlinear structural stiffness effects.
- Post-flutter limit-cycle oscillations.

### Optimization of Nonlinear Aeroelastic Response

Above the flutter boundary, geometric nonlinearities may arrest the growth of structural oscillations.

The resulting finite-amplitude limit-cycle oscillations may require different structural reinforcement patterns from those obtained through linear flutter optimization.

### Improved Optimization Algorithms

The authors identify the nonsmooth aeroelastic stability boundary as an important numerical challenge.

They suggest investigating hybrid optimization strategies combining gradient-based and nongradient-based methods.

Such approaches may improve the ability to traverse difficult regions of the design space associated with competing aeroelastic instability mechanisms.

## Key Figures

| Figure | Journal page | Description |
|---|---:|---|
| Figure 1 | 1198 | Aeroelastic eigenvalue validation against Attar and Dowell |
| Figure 2 | 1198 | Four wing planforms |
| Figure 3 | 1198 | Baseline and optimized aeroelastic eigenvalue trajectories for Case A |
| Figure 4 | 1199 | Optimization convergence and switching between flutter and divergence |
| Figure 5 | 1199 | Elemental thickness sensitivities of flutter and divergence speeds |
| Figure 6 | 1200 | Case A structural topologies and Pareto front |
| Figure 7 | 1200 | Structural natural frequencies along the Case A Pareto front |
| Figure 8 | 1200 | Time-domain verification of optimized and uniform structures |
| Figure 9 | 1201 | Case B structural topologies and Pareto front |
| Figure 10 | 1201 | Forward-swept wing topologies and Pareto front |
| Figure 11 | 1202 | Static bending-torsion coupling of forward-swept wings |
| Figure 12 | 1202 | Backward-swept wing topologies and Pareto front |

### Figures Particularly Worth Revisiting

- **Figure 4:** Illustrates the numerical difficulty associated with switching between flutter and divergence during optimization.

- **Figure 5:** Provides direct insight into the spatial differences between flutter and divergence sensitivity fields.

- **Figure 6:** Demonstrates the evolution of optimal structural topology as the emphasis on lightweight design increases.

- **Figure 7:** Demonstrates the limitations of using structural natural frequency separation as a surrogate for flutter stability.

- **Figure 8:** Provides time-domain confirmation that equal-mass structures can have substantially different aeroelastic stability characteristics.

- **Figures 10 and 11:** Demonstrate passive aeroelastic tailoring through topology-induced bending-torsion coupling in a forward-swept isotropic wing.

## Conclusions

> [!success] Principal Takeaway
> Structural topology optimization can directly improve aeroelastic stability through the redistribution of structural stiffness and inertia. Analytical sensitivities of the coupled aeroelastic stability boundary enable gradient-based optimization with numerous structural design variables. The resulting optimized structures outperform uniform-thickness wings and demonstrate that favorable bending-torsion coupling can be generated through structural geometry without relying on composite material anisotropy.

The paper establishes the following principles:

1. Critical aeroelastic stability speeds can be directly optimized using analytical sensitivities of the coupled aeroelastic Jacobian.

2. Variable-thickness structural topology optimization can significantly improve flutter speed without increasing structural mass.

3. The governing instability can switch between flutter and static divergence during optimization.

4. Switching between instability mechanisms creates nonsmooth optimization landscapes and can reduce convergence robustness.

5. Optimal structural reinforcement patterns depend strongly on the relative importance of structural mass and aeroelastic stability.

6. Structural topology optimization can reproduce classical aeroelastic tailoring mechanisms, including natural frequency separation, localized mass balancing, and bending-induced washout.

7. Forward-swept wings can be stabilized through diagonal structural reinforcement that counteracts their natural wash-in tendency.

8. Structural eigenvalue optimization is not universally equivalent to direct flutter optimization.

9. Pareto fronts provide a more comprehensive understanding of aeroelastic structural design than isolated single-objective optimization results.

## Related Concepts

- [[Aeroelastic Tailoring]]
- [[Passive Aeroelastic Tailoring]]
- [[Aeroelastic Topology Optimization]]
- [[Topology Optimization]]
- [[Variable Thickness Optimization]]
- [[Structural Optimization]]
- [[Flutter]]
- [[Static Divergence]]
- [[Aeroelastic Stability]]
- [[Bending Torsion Coupling]]
- [[Washout]]
- [[Wash-In]]
- [[Forward Swept Wings]]
- [[Backward Swept Wings]]
- [[Mass Balancing]]
- [[Hopf Bifurcation]]
- [[Bifurcation Analysis]]
- [[Aeroelastic Jacobian]]
- [[Eigenvalue Sensitivity Analysis]]
- [[Structural Eigenvalue Optimization]]
- [[Modal Reduction]]
- [[State Space Formulation]]
- [[Vortex Lattice Method]]
- [[Quasi Steady Aerodynamics]]
- [[Discrete Kirchhoff Triangle]]
- [[Fluid Structure Interaction]]
- [[Multiobjective Optimization]]
- [[Pareto Front]]
- [[Weighted Sum Optimization]]
- [[Nonsmooth Optimization]]
- [[Limit Cycle Oscillations]]
- [[Multidisciplinary Design Optimization]]

## Related Papers

- [[Maute and Allen (2004) - Conceptual Design of Aeroelastic Structures by Topology Optimization]]

- [[Maute and Reich (2006) - Integrated Multidisciplinary Topology Optimization Approach to Adaptive Wing Design]]

- [[Stanford and Ifju (2009) - Aeroelastic Topology Optimization of Membrane Structures for Micro Air Vehicles]]

- [[De Leon et al. (2012) - Aeroelastic Tailoring Using Fiber Orientation and Topology Optimization]]

- [[Shirk et al. (1986) - Aeroelastic Tailoring Theory Practice and Promise]]

## Related References

### Foundational Aeroelasticity

- Bisplinghoff, R., Ashley, H., and Halfman, R. (1955). Aeroelasticity. Addison-Wesley.

- Livne, E. (2003). Future of airplane aeroelasticity. Journal of Aircraft, 40(6), 1066–1092.
  DOI: 10.2514/2.7218

- Shirk, M., Hertz, T., and Weisshaar, T. (1986). Aeroelastic tailoring: Theory, practice, and promise. Journal of Aircraft, 23(1), 6–18.
  DOI: 10.2514/3.45260

### Aeroelastic Topology Optimization

- Maute, K., and Allen, M. (2004). Conceptual design of aeroelastic structures by topology optimization. Structural and Multidisciplinary Optimization, 27(1), 27–42.
  DOI: 10.1007/s00158-003-0362-z

- Maute, K., and Reich, G. (2006). Integrated multidisciplinary topology optimization approach to adaptive wing design. Journal of Aircraft, 43(1), 253–263.
  DOI: 10.2514/1.12802

- Gomes, A., and Suleman, A. (2008). Topology optimization of a reinforced wing box for enhanced roll maneuvers. AIAA Journal, 46(3), 548–556.
  DOI: 10.2514/1.23028

- Stanford, B., and Ifju, P. (2009). Aeroelastic topology optimization of membrane structures for micro air vehicles. Structural and Multidisciplinary Optimization, 38(3), 301–316.
  DOI: 10.1007/s00158-008-0292-x

- Yoon, G. (2010). Topology optimization for stationary fluid-structure interaction problems using a new monolithic formulation. International Journal for Numerical Methods in Engineering, 82(5), 591–616.
  DOI: 10.1002/nme.2777

### Aeroelastic Stability Optimization

- Seyranian, A. (1982). Sensitivity analysis and optimization of aeroelastic stability. International Journal of Solids and Structures, 18(9), 791–807.
  DOI: 10.1016/0020-7683(82)90036-1

- Butler, R., and Banerjee, J. (1996). Optimum design of bending-torsion coupled beams with frequency or aeroelastic constraints. Computers & Structures, 60(5), 715–724.
  DOI: 10.1016/0045-7949(95)00451-3

- Pastilha, P. (2007). Structural optimization for flutter instability problems. M.S. thesis, Technical University of Lisbon.

### Flutter and Bifurcation Analysis

- Morton, S., and Beran, P. (1999). Hopf-bifurcation analysis of airfoil flutter at transonic speeds. Journal of Aircraft, 36(2), 421–429.
  DOI: 10.2514/2.2447

- Badcock, K., Woodgate, M., and Richards, B. (2004). Hopf bifurcation calculations for a symmetric airfoil in transonic flow. AIAA Journal, 42(5), 883–892.
  DOI: 10.2514/1.9584

- Woodgate, M., and Badcock, K. (2007). Fast prediction of transonic aeroelastic stability and limit cycles. AIAA Journal, 45(6), 1370–1381.
  DOI: 10.2514/1.25604

- Badcock, K., and Woodgate, M. (2010). Bifurcation prediction of large-order aeroelastic models. AIAA Journal, 48(6).
  DOI: 10.2514/1.40961

### Aeroelastic Validation

- Attar, P., Dowell, E., and Tang, D. (2003). A theoretical and experimental investigation of the effects of a steady angle of attack on the nonlinear flutter of a delta wing plate model. Journal of Fluids and Structures, 17(2), 243–259.
  DOI: 10.1016/S0889-9746(02)00123-8

### Numerical Methods

- Bendsøe, M., and Sigmund, O. (2003). Topology Optimization: Theory, Methods, and Applications. Springer.

- Katz, J., and Plotkin, A. (2001). Low-Speed Aerodynamics. Cambridge University Press.

## Citation

Stanford, B., and Beran, P. (2011). Optimal structural topology of a platelike wing for subsonic aeroelastic stability. Journal of Aircraft, 48(4), 1193–1203.

https://doi.org/10.2514/1.C031185

## BibTeX

@article{stanford2011optimal,
  title   = {Optimal Structural Topology of a Platelike Wing
             for Subsonic Aeroelastic Stability},
  author  = {Stanford, Bret and Beran, Philip},
  journal = {Journal of Aircraft},
  volume  = {48},
  number  = {4},
  pages   = {1193--1203},
  year    = {2011},
  doi     = {10.2514/1.C031185}
}

## Critical Reading Notes

- The paper directly optimizes the coupled aeroelastic stability boundary rather than an uncoupled structural eigenvalue.

- The aerodynamic model is quasi-steady, not a fully unsteady vortex lattice method.

- The optimization is more accurately characterized as variable-thickness topology optimization than conventional binary material-void topology optimization.

- The cubic relationship between plate thickness and bending stiffness arises from physical plate mechanics rather than artificial SIMP penalization.

- The analytical critical-speed sensitivity is valid for a simple eigenvalue and a regular stability crossing.

- The switching between flutter and divergence generally creates a nonsmooth objective rather than necessarily a discontinuous objective value.

- The weighted-sum formulation does not guarantee recovery of all Pareto-optimal solutions.

- The forward-swept wing results contain explicitly identified dominated solutions.

- The reported 35.5% flutter speed improvement is calculated from the equal-volume comparison of 54.3 m/s and 73.6 m/s.

- The optimized forward-swept structure demonstrates favorable effective bending-torsion coupling despite using isotropic structural material.

- The paper demonstrates that structural natural frequency separation is an imperfect surrogate for direct flutter optimization.

- The comparison with De Leon et al. (2012) is an additional cross-paper methodological comparison and is not part of the original Stanford and Beran paper.

- Several equations in this note are expanded or rewritten in equivalent mathematical notation to clarify their physical and numerical interpretation.