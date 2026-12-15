---
title: Aeroelastic tailoring using fiber orientation and topology optimization
authors:
  - D. M. De Leon
  - C. E. de Souza
  - J. S. O. Fonseca
  - R. G. A. da Silva
year: 2012
journal: Structural and Multidisciplinary Optimization
volume: 46
pages: 663-677
doi: 10.1007/s00158-012-0790-8
tags:
  - AeroelasticTailoring
  - TopologyOptimization
  - CompositeStructures
  - FiberOrientation
  - Flutter
  - EigenvalueOptimization
  - VariableStiffness
  - StructuralOptimization
  - MDO
---

# De Leon et al. (2012) – Aeroelastic Tailoring Using Fiber Orientation and Topology Optimization

**DOI:** https://doi.org/10.1007/s00158-012-0790-8

## TL;DR

> [!abstract] Summary
> This paper presents an aeroelastic tailoring methodology for laminated composite structures using spatially varying fiber orientations and density-based topology optimization. Rather than directly optimizing flutter speed through fully coupled aeroelastic sensitivities, the authors maximize structural eigenvalues associated with the vibration modes responsible for flutter. Two optimization approaches are investigated: fixed eigenvalue maximization and an adaptive finite-difference-based methodology that identifies the critical eigenvalue at each optimization iteration. Subsequently, topology optimization is performed to minimize structural mass while retaining a prescribed eigenvalue. The combined methodology achieves an approximately 18% reduction in structural mass and a 54.2% increase in flutter speed relative to the baseline configuration.

## Research Motivation

- Lightweight aircraft wings are increasingly susceptible to aeroelastic instabilities due to their structural flexibility.
- High-aspect-ratio wings can experience significant elastic deformation, flutter, and limit cycle oscillations.
- Composite materials provide directional stiffness properties that can be exploited to improve aeroelastic performance.
- Conventional aeroelastic tailoring primarily considers laminate stacking sequences, structural dimensions, and lamination parameters.
- Advances in tow-steering manufacturing technologies enable spatially varying fiber orientations.
- Topology optimization provides additional design freedom through the spatial distribution of structural material.
- Direct optimization of flutter speed can be computationally expensive because of repeated aeroelastic analyses and mode-switching phenomena.
- Structural eigenvalue optimization provides an alternative mechanism for improving aeroelastic stability.

## Main Contributions

- Development of an aeroelastic tailoring framework based on pointwise fiber orientation optimization.
- Maximization of structural eigenvalues associated with flutter-critical vibration modes.
- Development of the Aeroelastic Optimization Method by Finite Difference (AOMFD).
- Analytical computation of structural eigenvalue sensitivities.
- Treatment of repeated eigenvalues during structural optimization.
- Integration of fiber orientation optimization with density-based topology optimization.
- Demonstration of simultaneous structural mass reduction and flutter speed improvement.

## Numerical Methodology

| Component | Method |
|---|---|
| Aerodynamic solver | ZAERO |
| Unsteady aerodynamic model | ZONA 6 |
| Aerodynamic formulation | Discrete lifting surface method |
| Flutter analysis | g-method |
| Structural analysis | Finite element method |
| Structural element | Eight-node serendipity quadrilateral shell |
| Composite formulation | First-Order Shear Deformation Theory (FSDT) |
| Degrees of freedom per node | 5 |
| Fluid-structure coupling | Surface spline interpolation |
| Structural sensitivity analysis | Analytical eigenvalue differentiation |
| Flutter sensitivity analysis | Forward finite differences |
| Optimization algorithm | Sequential Linear Programming (SLP) |
| Topology optimization | Density-based material distribution |
| Material interpolation | SIMP |
| Penalization strategy | Continuation method |

## Aeroelastic Governing Equations

The general aeroelastic equation of motion is expressed as:

$$
\mathbf{M}\ddot{\mathbf{q}}
+
\mathbf{C}\dot{\mathbf{q}}
+
\mathbf{K}\mathbf{q}
=
\mathbf{F}_{ext}
$$

where:

- $\mathbf{M}$ is the structural mass matrix.
- $\mathbf{C}$ is the structural damping matrix.
- $\mathbf{K}$ is the structural stiffness matrix.
- $\mathbf{q}$ is the structural displacement vector.
- $\mathbf{F}_{ext}$ represents the external aerodynamic forces.

The aerodynamic loading is transferred to the structural mesh through:

$$
\mathbf{F}_{ext}
=
\mathbf{G}_s^T
\mathbf{F}_a
$$

where $\mathbf{G}_s$ is the interpolation matrix connecting the structural and aerodynamic discretizations.

The corresponding displacement transfer is:

$$
\mathbf{q}_a
=
\mathbf{G}_s\mathbf{q}_e
$$

Surface spline interpolation is employed to transfer structural displacements to aerodynamic control points.

## Modal Reduction

The structural displacement field is approximated using a truncated modal basis:

$$
\mathbf{q}
=
\boldsymbol{\Phi}_e\bar{\mathbf{q}}
$$

where:

- $\boldsymbol{\Phi}_e$ contains the structural eigenvectors.
- $\bar{\mathbf{q}}$ contains the generalized modal coordinates.

The generalized structural mass and stiffness matrices are:

$$
\widetilde{\mathbf{M}}
=
\boldsymbol{\Phi}_e^T
\mathbf{M}
\boldsymbol{\Phi}_e
$$

$$
\widetilde{\mathbf{K}}
=
\boldsymbol{\Phi}_e^T
\mathbf{K}
\boldsymbol{\Phi}_e
$$

The aerodynamic modal displacements are obtained as:

$$
\boldsymbol{\Phi}_a
=
\mathbf{G}_s\boldsymbol{\Phi}_e
$$

Modal reduction significantly decreases the dimensionality of the aeroelastic stability problem.

The first five structural vibration modes are retained in the aeroelastic analyses presented in the paper.

## Unsteady Aerodynamic Modeling

The unsteady aerodynamic forces are expressed as:

$$
\mathbf{F}_a
=
q_\infty
\mathbf{A}(ik)
\mathbf{q}_a
$$

where:

- $q_\infty$ is the freestream dynamic pressure.
- $\mathbf{A}(ik)$ is the aerodynamic influence coefficient matrix.
- $k$ is the reduced frequency.

The dynamic pressure is:

$$
q_\infty
=
\frac{1}{2}\rho_\infty U_\infty^2
$$

The reduced frequency is defined as:

$$
k
=
\frac{\omega b}{U_\infty}
$$

where $b$ is the reference semi-chord.

The generalized aerodynamic influence coefficient matrix is:

$$
\mathbf{Q}_A(ik)
=
\boldsymbol{\Phi}_e^T
\mathbf{G}_s^T
\mathbf{A}(ik)
\mathbf{G}_s
\boldsymbol{\Phi}_e
$$

The ZONA 6 aerodynamic formulation is a discrete lifting surface approach related to the Doublet Lattice Method (DLM).

The aeroelastic stability problem is solved in the frequency domain using ZAERO.

## Flutter Analysis

Flutter is identified using velocity-damping-frequency (VGF) diagrams.

These diagrams represent:

- Aeroelastic modal frequencies as a function of freestream velocity.
- Aeroelastic damping as a function of freestream velocity.
- Interactions between structural vibration modes.
- The onset of aeroelastic instability.

The flutter boundary is identified when the relevant aeroelastic damping coefficient crosses zero:

$$
g(V_f)=0
$$

where $V_f$ is the flutter onset velocity.

In the configurations investigated, flutter primarily occurs through frequency coalescence involving the first torsional mode and a preceding bending mode.

> [!important] Physical Mechanism
> Increasing the separation between the relevant bending and torsional natural frequencies can delay their aeroelastic interaction to higher flight velocities. The authors exploit this mechanism through structural eigenvalue optimization.

## Structural Modeling

The structural analysis employs an eight-node quadrilateral shell element based on the degenerated solid formulation of Ahmad et al. (1970).

Each node contains five degrees of freedom:

$$
\mathbf{q}_i
=
\begin{bmatrix}
u_1 & u_2 & u_3 & \Theta_1 & \Theta_2
\end{bmatrix}^T
$$

The laminate is modeled using First-Order Shear Deformation Theory (FSDT).

Unlike Classical Lamination Theory (CLT), FSDT permits transverse shear deformation by relaxing the requirement that transverse normals remain perpendicular to the deformed midsurface.

The laminate constitutive relationship is:

$$
\begin{bmatrix}
\mathbf{N}\\
\mathbf{M}
\end{bmatrix}
=
\begin{bmatrix}
\mathbf{A} & \mathbf{B}\\
\mathbf{B} & \mathbf{D}
\end{bmatrix}
\begin{bmatrix}
\boldsymbol{\varepsilon}\\
\boldsymbol{\kappa}
\end{bmatrix}
$$

where:

- $\mathbf{A}$ is the extensional stiffness matrix.
- $\mathbf{B}$ is the extension-bending coupling matrix.
- $\mathbf{D}$ is the bending stiffness matrix.
- $\boldsymbol{\varepsilon}$ represents midplane strains.
- $\boldsymbol{\kappa}$ represents plate curvatures.

The laminate stiffness matrices are obtained by integrating the transformed ply stiffness matrices through the laminate thickness.

### Extensional Stiffness

$$
\mathbf{A}
=
\sum_{k=1}^{n_p}
\overline{\mathbf{Q}}_k
(z_{k+1}-z_k)
$$

### Extension-Bending Coupling Stiffness

$$
\mathbf{B}
=
\frac{1}{2}
\sum_{k=1}^{n_p}
\overline{\mathbf{Q}}_k
(z_{k+1}^2-z_k^2)
$$

### Bending Stiffness

$$
\mathbf{D}
=
\frac{1}{3}
\sum_{k=1}^{n_p}
\overline{\mathbf{Q}}_k
(z_{k+1}^3-z_k^3)
$$

where:

- $\overline{\mathbf{Q}}_k$ is the transformed constitutive matrix of ply $k$.
- $z_k$ represents the through-thickness ply coordinate.
- $n_p$ is the number of plies.

The transformed constitutive matrix depends on the local fiber orientation.

Consequently, spatial variations in fiber orientation modify the global stiffness matrix and the structural vibration characteristics without changing structural mass.

## Structural Eigenvalue Problem

The undamped free-vibration equation is:

$$
\mathbf{M}\ddot{\mathbf{q}}
+
\mathbf{K}\mathbf{q}
=
0
$$

Assuming harmonic motion yields the generalized eigenvalue problem:

$$
(\mathbf{K}-\lambda_i\mathbf{M})
\boldsymbol{\Phi}_i
=
0
$$

where:

$$
\lambda_i=\omega_i^2
$$

and:

- $\lambda_i$ is the structural eigenvalue.
- $\omega_i$ is the natural angular frequency.
- $\boldsymbol{\Phi}_i$ is the corresponding structural eigenvector.

The eigenvectors are mass-normalized:

$$
\boldsymbol{\Phi}_i^T
\mathbf{M}
\boldsymbol{\Phi}_j
=
\delta_{ij}
$$

where $\delta_{ij}$ is the Kronecker delta.

The natural frequency in Hz is:

$$
f_i=\frac{\sqrt{\lambda_i}}{2\pi}
$$

## Design Parameterization

Two sets of structural design variables are considered.

### Fiber Orientation Design Variables

The fiber orientation is independently parameterized for each finite element and each composite ply.

$$
\boldsymbol{\theta}
=
\begin{bmatrix}
\theta_1 & \theta_2 & \cdots & \theta_{n_\theta}
\end{bmatrix}^T
$$

The number of fiber orientation design variables is:

$$
n_\theta=n_e n_p
$$

where:

- $n_e$ is the number of finite elements.
- $n_p$ is the number of composite plies.

This parameterization enables spatially varying material anisotropy throughout the structure.

### Topology Design Variables

The material distribution is represented by elemental pseudo-densities:

$$
\boldsymbol{\rho}
=
\begin{bmatrix}
\rho_1 & \rho_2 & \cdots & \rho_{n_\rho}
\end{bmatrix}^T
$$

The density bounds are:

$$
0.001\leq\rho_i\leq1
$$

where:

- $\rho_i=1$ represents solid material.
- $\rho_i\approx0$ represents void.
- Intermediate densities are discouraged through penalization.

Topology optimization is performed only on the external composite plies in the final demonstration.

## Optimization Strategy I: Fixed Eigenvalue Maximization

The first optimization methodology performs an initial aeroelastic analysis to identify the structural vibration mode primarily responsible for flutter.

The corresponding structural eigenvalue is then maximized by modifying the fiber orientation distribution.

The optimization problem is:

$$
\max_{\boldsymbol{\theta}}
\quad
J(\boldsymbol{\theta})
=
\frac{\lambda_f(\boldsymbol{\theta})}
{\lambda_{f,0}}
$$

where:

- $\lambda_f$ is the structural eigenvalue associated with the flutter-critical mode.
- $\lambda_{f,0}$ is the corresponding baseline eigenvalue.

The objective is to increase the separation between the natural frequencies associated with flutter.

### Optimization Workflow

1. Assemble the structural mass and stiffness matrices.
2. Solve the structural eigenvalue problem.
3. Perform an initial ZAERO flutter analysis.
4. Identify the flutter-critical structural mode.
5. Compute the selected eigenvalue.
6. Evaluate analytical eigenvalue sensitivities.
7. Update the fiber orientations using SLP.
8. Repeat until convergence.
9. Perform a final ZAERO flutter analysis.

### Advantages

- Relatively inexpensive.
- Analytical structural sensitivities.
- Avoids repeated aeroelastic analyses during optimization.
- Suitable for problems with many fiber orientation variables.

### Limitations

- The initially selected structural mode may cease to govern flutter as the design evolves.
- Maximizing a single structural eigenvalue does not necessarily maximize flutter speed.
- The evolving mode shapes may change the aerodynamic coupling.
- The approach relies on the initial aeroelastic analysis remaining relevant throughout optimization.

Figure 1 (p. 669) illustrates the complete optimization workflow.

## Analytical Eigenvalue Sensitivities

The sensitivity of a simple structural eigenvalue with respect to a design variable $\theta_i$ is:

$$
\frac{\partial\lambda_j}{\partial\theta_i}
=
\frac{
\boldsymbol{\Phi}_j^T
\left(
\frac{\partial\mathbf{K}}{\partial\theta_i}
-
\lambda_j
\frac{\partial\mathbf{M}}{\partial\theta_i}
\right)
\boldsymbol{\Phi}_j
}{
\boldsymbol{\Phi}_j^T
\mathbf{M}
\boldsymbol{\Phi}_j
}
$$

For fiber orientation optimization, the structural mass matrix is independent of fiber orientation:

$$
\frac{\partial\mathbf{M}}{\partial\theta_i}=0
$$

Using mass-normalized eigenvectors, the sensitivity reduces to:

$$
\boxed{
\frac{\partial\lambda_j}{\partial\theta_i}
=
\boldsymbol{\Phi}_j^T
\frac{\partial\mathbf{K}}{\partial\theta_i}
\boldsymbol{\Phi}_j
}
$$

The corresponding natural frequency sensitivity is:

$$
\frac{\partial\omega_j}{\partial\theta_i}
=
\frac{1}{2\sqrt{\lambda_j}}
\frac{\partial\lambda_j}{\partial\theta_i}
$$

> [!important] Computational Advantage
> Structural eigenvalue sensitivities can be evaluated analytically using the structural eigenvectors and derivatives of the stiffness matrix. Therefore, finite-difference perturbations of every individual fiber orientation variable are unnecessary.

## Repeated Eigenvalues and Mode Switching

During structural optimization, the natural frequencies may approach one another, resulting in repeated or nearly repeated eigenvalues.

For example:

$$
\lambda_i\approx\lambda_{i+1}
$$

Under these circumstances, the standard sensitivity expression for a simple eigenvalue is insufficient.

The authors employ the method proposed by Ojalvo (1988).

For an eigenvalue with multiplicity $k$, a projected sensitivity matrix is constructed:

$$
P_{mn}
=
\boldsymbol{\Phi}_m^T
\frac{\partial\mathbf{K}}{\partial\theta_i}
\boldsymbol{\Phi}_n
$$

where $\boldsymbol{\Phi}_m$ and $\boldsymbol{\Phi}_n$ belong to the repeated eigenspace.

The eigenvalues of $\mathbf{P}$ provide the directional eigenvalue derivatives associated with that eigenspace.

The optimization algorithm uses the extreme derivative values to account for the repeated eigenvalues collectively.

The procedure monitors the separation between eigenvalues using a prescribed tolerance.

Figure 2 (p. 670) illustrates the first torsional mode approaching and crossing the second bending mode during optimization.

> [!note] Two Different Mode-Switching Problems
> The paper distinguishes between structural eigenvalue switching and changes in the aeroelastic mode responsible for flutter. Structural eigenvalue switching occurs within the structural eigenproblem, whereas flutter-mode switching occurs within the coupled aeroelastic stability problem. These are distinct phenomena requiring different numerical treatments.

## Optimization Strategy II: AOMFD

### Aeroelastic Optimization Method by Finite Difference

The second optimization methodology addresses the possibility that the flutter-critical mode changes during optimization.

Instead of selecting a single structural eigenvalue at the beginning, the algorithm performs aeroelastic analyses during every optimization iteration.

The intended optimization objective is:

$$
\max_{\boldsymbol{\theta}}
\quad
V_f(\boldsymbol{\theta})
$$

The authors approximate the dependence of flutter velocity on fiber orientation through the structural eigenvalues:

$$
V_f
\approx
V_f(\boldsymbol{\lambda}(\boldsymbol{\theta}))
$$

The flutter velocity sensitivity with respect to an individual structural eigenvalue is approximated using forward finite differences:

$$
\frac{\partial V_f}{\partial\lambda_i}
\approx
\frac{
V_f(\lambda_i+\Delta\lambda_i)
-
V_f(\lambda_i)
}{
\Delta\lambda_i
}
$$

During this perturbation, the structural eigenvectors are assumed to remain unchanged.

The structural eigenvalue sensitivities with respect to fiber orientation are computed analytically.

For a selected eigenvalue, the corresponding approximate chain-rule contribution is:

$$
\frac{\partial V_f}{\partial\theta_j}
\approx
\frac{\partial V_f}{\partial\lambda_i}
\frac{\partial\lambda_i}{\partial\theta_j}
$$

The structural eigenvalue associated with the largest positive flutter velocity sensitivity is selected:

$$
i^*
=
\underset{i}{\operatorname{argmax}}
\left(
\frac{\partial V_f}{\partial\lambda_i}
\right)
$$

The selected eigenvalue is then maximized using SLP.

### AOMFD Workflow

1. Assemble the structural mass and stiffness matrices.
2. Solve the structural eigenvalue problem.
3. Perform the baseline flutter analysis for the current design.
4. Perturb each significant structural eigenvalue individually.
5. Perform a flutter analysis for each perturbed eigenvalue.
6. Compute flutter velocity sensitivities using finite differences.
7. Identify the eigenvalue with the largest positive flutter sensitivity.
8. Compute analytical sensitivities of the selected eigenvalue.
9. Update the fiber orientations using SLP.
10. Repeat until convergence.

Figure 3 (p. 671) illustrates the AOMFD optimization workflow.

### Advantages

- Adaptively identifies the structural eigenvalue most beneficial to flutter performance.
- Accounts for changes in the critical aeroelastic mechanism during optimization.
- Avoids finite differences with respect to every structural design variable.
- Produces higher flutter velocities than fixed eigenvalue optimization in the reported test cases.

### Limitations

- Requires multiple aeroelastic analyses during each optimization iteration.
- Assumes unchanged structural eigenvectors during eigenvalue perturbations.
- Does not compute the complete derivative of flutter velocity with respect to all structural design variables.
- Selects a single eigenvalue for maximization at each iteration rather than simultaneously using all modal sensitivity contributions.

> [!warning] Important Methodological Distinction
> AOMFD is not a fully coupled aeroelastic adjoint method. It is a hybrid sensitivity-based optimization strategy combining finite-difference flutter sensitivities with analytical structural eigenvalue sensitivities. The eigenvalue sensitivities are used to select a structural optimization objective at each iteration.

## Optimization Strategy III: Topology Optimization

After optimizing the fiber orientation distribution, topology optimization is performed to reduce structural mass.

The material distribution is represented using a continuous pseudo-density field.

The underlying binary material distribution problem is relaxed into a continuous density-based formulation.

The unpenalized optimization problem is:

$$
\begin{aligned}
\min_{\boldsymbol{\rho}}\quad
& J(\boldsymbol{\rho})
=
\boldsymbol{\rho}^T\mathbf{V}\\
\text{subject to}\quad
& \lambda(\boldsymbol{\rho})
-
\lambda_{\mathrm{lim}}
\geq0\\
& 0<\rho_i\leq1
\end{aligned}
$$

where:

- $\boldsymbol{\rho}$ is the vector of elemental pseudo-densities.
- $\mathbf{V}$ contains the elemental material volumes.
- $\lambda$ is the selected structural eigenvalue.
- $\lambda_{\mathrm{lim}}$ is the prescribed minimum allowable eigenvalue.

For constant material density, minimizing material volume is equivalent to minimizing structural mass.

The eigenvalue constraint preserves a portion of the aeroelastic performance improvement obtained through fiber orientation optimization.

> [!important] Indirect Flutter Constraint
> Although the overall objective is to retain improved flutter performance, the topology optimization problem explicitly constrains a structural eigenvalue rather than directly constraining flutter velocity. The final flutter velocity is subsequently evaluated using ZAERO.

## Material Penalization

The authors employ SIMP-type material penalization to discourage intermediate material densities.

The penalized volume objective is expressed as:

$$
s(\rho)
=
\int_\Omega
\left[
\rho^{1/p}
+
\alpha\rho(1-\rho)
\right]
d\Omega
$$

where:

- $p$ is the objective penalization parameter.
- $\alpha$ is an additional intermediate-density penalty parameter.
- $\rho$ is the local pseudo-density.

The objective sensitivity for an elemental density is:

$$
\frac{\partial s}{\partial\rho_i}
=
\left[
\frac{1}{p}
\rho_i^{1/p-1}
+
\alpha(1-2\rho_i)
\right]
V_i
$$

The optimization parameters reported for the topology optimization examples are:

| Parameter | Value |
|---|---:|
| Material penalization parameter, $q$ | 5 |
| Objective penalization parameter, $p$ | 8 |
| Additional penalty parameter, $\alpha$ | 0.3 |
| Minimum pseudo-density | 0.001 |

The authors employ a continuation strategy:

1. Solve the topology optimization problem without objective penalization.
2. Use the resulting material distribution as the initial design.
3. Introduce objective penalization.
4. Drive intermediate densities toward solid or void.

The continuation procedure improves the discreteness of the final material distribution, although global convergence is not guaranteed.

## Eigenvalue Sensitivities for Topology Optimization

Unlike fiber orientation optimization, density-based topology optimization modifies both the structural stiffness and mass matrices.

The general eigenvalue sensitivity expression is therefore required:

$$
\frac{\partial\lambda_j}{\partial\rho_i}
=
\boldsymbol{\Phi}_j^T
\left(
\frac{\partial\mathbf{K}}{\partial\rho_i}
-
\lambda_j
\frac{\partial\mathbf{M}}{\partial\rho_i}
\right)
\boldsymbol{\Phi}_j
$$

assuming mass-normalized eigenvectors.

The first term represents the influence of material distribution on modal stiffness.

The second term represents the influence of material distribution on modal inertia.

Material removal can therefore either increase or decrease a natural frequency depending on the relative changes in stiffness and mass.

## Combined Optimization Framework

The complete methodology is sequential rather than simultaneous.

### Stage 1: Fiber Orientation Optimization

$$
\max_{\boldsymbol{\theta}}
\quad
\lambda_f(\boldsymbol{\theta})
$$

- Maintain the initial material distribution.
- Modify the spatial distribution of fiber orientations.
- Increase the relevant structural eigenvalue.
- Improve flutter performance.

### Stage 2: Topology Optimization

$$
\begin{aligned}
\min_{\boldsymbol{\rho}}\quad
& J(\boldsymbol{\rho})\\
\text{subject to}\quad
& \lambda_f(\boldsymbol{\rho})
\geq\lambda_{\mathrm{lim}}
\end{aligned}
$$

- Retain the optimized fiber orientation distribution.
- Remove structurally less beneficial material.
- Permit a controlled reduction in the previously maximized eigenvalue.
- Reduce structural mass while retaining improved flutter performance.

### Stage 3: Aeroelastic Verification

- Perform a final ZAERO analysis.
- Determine the updated flutter velocity.
- Verify the aeroelastic stability improvement.

Figure 15 (p. 676) illustrates the transition from eigenvalue maximization to volume minimization.

## Test Configuration

The methodology is demonstrated using a cantilevered graphite-epoxy composite flat plate representative of a simplified wing.

| Parameter | Value |
|---|---:|
| Plate span | 0.45 m |
| Plate chord | 0.08 m |
| Aspect ratio | 5.625 |
| Ply thickness | 0.0005 m |
| Composite material density | 1793 kg/m³ |
| Air density | 1.225 kg/m³ |
| Mach number | 0.1 |
| Number of retained structural modes | 5 |
| Structural boundary condition | Cantilevered |

### Composite Material Properties

| Property | Value |
|---|---:|
| $E_1$ | 29.090 GPa |
| $E_2$ | 8.841 GPa |
| $E_3$ | 8.841 GPa |
| $G_{12}$ | 2.726 GPa |
| $G_{13}$ | 2.726 GPa |
| $G_{23}$ | 1.205 GPa |
| $\nu_{12}$ | 0.1434 |
| $\nu_{13}$ | 0.1434 |
| $\nu_{23}$ | 0.2933 |

## Results I: Unsymmetric Two-Ply Laminate

The baseline laminate configuration is:

$$
[0^\circ,90^\circ]
$$

The initial structural natural frequencies are:

| Mode | Frequency |
|---|---:|
| 1 | 3.18 Hz |
| 2 | 16.56 Hz |
| 3 | 20.09 Hz |
| 4 | 52.57 Hz |
| 5 | 56.21 Hz |

The baseline flutter velocity is approximately:

$$
V_{f,0}=7.3\ \mathrm{m/s}
$$

The instability is associated with frequency coalescence between the first bending and first torsional modes.

The second structural mode is initially identified as the flutter-critical torsional mode.

### Optimization Results

| Parameter | Baseline | Fixed eigenvalue | AOMFD |
|---|---:|---:|---:|
| Flutter velocity (m/s) | 7.3 | 18.8 | 19.7 |
| Flutter velocity improvement | — | 157.5% | 169.9% |
| Optimization iterations | — | 35 | 22 |
| Computational time (s) | — | 2117 | 3575 |

### Key Findings

- Both optimization approaches substantially improve flutter velocity.
- The selected structural eigenvalue more than doubles during fixed eigenvalue optimization.
- The first torsional mode crosses the second bending mode during optimization.
- The critical torsional mode changes its numerical position from the second to the third structural mode.
- The physical flutter mechanism remains frequency coalescence.
- AOMFD achieves a 4.8% higher flutter velocity than fixed eigenvalue optimization.
- AOMFD requires fewer optimization iterations but approximately 68.9% more computational time based on Table 2.

Figures 8 and 11 show spatially varying fiber orientation distributions obtained using the two optimization methodologies.

## Results II: Symmetric Four-Ply Laminate

The initial laminate configuration is:

$$
[0^\circ,90^\circ]_s
$$

Equivalently:

$$
[0^\circ,90^\circ,90^\circ,0^\circ]
$$

The initial flutter velocity is:

$$
V_{f,0}=26.4\ \mathrm{m/s}
$$

### Optimization Results

| Parameter | Baseline | Fixed eigenvalue | AOMFD |
|---|---:|---:|---:|
| Flutter velocity (m/s) | 26.4 | 55.7 | 60.6 |
| Flutter velocity improvement | — | 111.0% | 129.5% |

### Key Findings

- Both optimization methods more than double the baseline flutter velocity.
- AOMFD achieves an 8.8% higher flutter velocity than fixed eigenvalue optimization.
- The optimized fiber orientations exhibit relatively small differences between the two methodologies.
- The flutter mechanism remains associated with the first torsional frequency approaching a preceding bending frequency.
- The optimized laminate delays the frequency coalescence to significantly higher velocities.

Figure 13 (p. 675) illustrates the optimized fiber orientation distributions across the four composite plies.

Figure 14 presents the corresponding VGF diagrams.

## Results III: Combined Fiber Orientation and Topology Optimization

The initial laminate configuration is:

$$
[0^\circ,0^\circ]_s
$$

Equivalently:

$$
[0^\circ,0^\circ,0^\circ,0^\circ]
$$

Fiber orientation optimization is performed first, followed by topology optimization.

Topology optimization is restricted to the first and fourth plies.

The two internal plies remain fully populated with material.

This restriction prevents the formation of internal voids within the laminate stacking sequence.

### Optimization Results

| Parameter | Baseline | Optimized | Improvement |
|---|---:|---:|---:|
| Flutter velocity (m/s) | 26.28 | 40.53 | +54.2% |
| Structural mass (kg) | 0.130 | 0.107 | -17.7% |

The structural mass reduction is:

$$
\Delta m
=
0.130-0.107
=
0.023\ \mathrm{kg}
$$

The percentage mass reduction is:

$$
\frac{0.130-0.107}{0.130}
\times100
=
17.7\%
$$

The percentage flutter velocity improvement is:

$$
\frac{40.53-26.28}{26.28}
\times100
=
54.2\%
$$

> [!success] Principal Quantitative Result
> The combined fiber orientation and topology optimization methodology produces a structure that is approximately 18% lighter while exhibiting a 54.2% higher flutter onset velocity than the baseline configuration.

### Optimized Material Distribution

Figure 17 (p. 676) illustrates the final topology and fiber orientation distribution.

The figure shows:

- Significant material removal from the external composite plies.
- A spatially varying, approximately diagonal material distribution in the outer plies.
- Fully populated internal plies.
- Spatially varying fiber orientations in the retained material.
- A largely discrete material distribution after penalization.

Figure 15 also shows that the external-ply volume fraction initially decreases during topology optimization and subsequently increases during the later penalization stage.

The external-ply volume fraction should not be confused with the total structural mass fraction.

## Summary of Flutter Improvements

| Configuration | Baseline (m/s) | Optimized (m/s) | Improvement |
|---|---:|---:|---:|
| Unsymmetric, fixed eigenvalue | 7.3 | 18.8 | 157.5% |
| Unsymmetric, AOMFD | 7.3 | 19.7 | 169.9% |
| Symmetric, fixed eigenvalue | 26.4 | 55.7 | 111.0% |
| Symmetric, AOMFD | 26.4 | 60.6 | 129.5% |
| Fiber orientation + topology | 26.28 | 40.53 | 54.2% |

The configurations have different initial stacking sequences and should not be interpreted as a single sequential optimization history.

## Important Physical Insights

### 1. Aeroelastic Tailoring Through Material Anisotropy

Spatially varying fiber orientations modify the structural stiffness distribution without increasing structural mass.

This enables changes in:

- Bending stiffness.
- Torsional stiffness.
- Bending-torsion coupling.
- Natural frequencies.
- Structural vibration mode shapes.
- Flutter onset velocity.

The results demonstrate that aeroelastic performance can be improved without simply adding structural material.

### 2. Flutter Suppression Through Modal Separation

Flutter frequently arises from interactions between structural vibration modes.

Increasing the natural frequency associated with the critical torsional mode can increase its separation from the bending mode.

This delays the aeroelastic interaction to higher freestream velocities in the investigated configurations.

However, this mechanism is not universally guaranteed for arbitrary aeroelastic systems.

### 3. Structural Mode Number Is Not a Physical Mode Identifier

A structural mode may change its numerical ordering as the design evolves.

For example, the first torsional mode may initially correspond to the second eigenvalue and subsequently correspond to the third eigenvalue.

Tracking only the eigenvalue index can therefore result in optimization of an unintended physical vibration mode.

### 4. Flutter Optimization and Structural Eigenvalue Optimization Are Distinct

Structural eigenvalues characterize the undamped structural system.

Flutter depends on the coupled interaction between:

- Structural stiffness.
- Structural inertia.
- Structural mode shapes.
- Unsteady aerodynamic forces.
- Aerodynamic damping.
- Flight velocity.

Consequently, increasing a structural natural frequency does not necessarily guarantee an increase in flutter velocity.

Aeroelastic verification remains essential.

### 5. Material Distribution Provides Additional Aeroelastic Design Freedom

Fiber orientation optimization modifies the constitutive stiffness distribution.

Topology optimization modifies both stiffness and inertia distributions.

The combination provides two complementary mechanisms for controlling the structural vibration characteristics.

### 6. Structural Mass Reduction and Flutter Improvement Are Not Necessarily Competing Outcomes

The combined optimization results demonstrate that a lighter structure can exhibit improved flutter performance when material is distributed appropriately.

The relevant design consideration is the spatial distribution of stiffness and inertia rather than structural mass alone.

## Comparison of Optimization Methodologies

| Feature | Fixed eigenvalue | AOMFD | Topology optimization |
|---|---|---|---|
| Design variables | Fiber angles | Fiber angles | Material densities |
| Intended objective | Flutter improvement | Flutter improvement | Mass reduction |
| Actual SLP objective | Selected eigenvalue | Adaptively selected eigenvalue | Material volume |
| Repeated flutter analyses | No | Yes | Not required by eigenvalue constraint |
| Analytical structural sensitivities | Yes | Yes | Yes |
| Flutter sensitivity calculation | No | Finite differences | No |
| Adaptive critical eigenvalue selection | No | Yes | No |
| Structural mass variation | No | No | Yes |
| Structural topology variation | No | No | Yes |

## Limitations

- Simplified cantilevered flat-plate geometry.
- Linear structural mechanics.
- Linearized unsteady aerodynamic formulation.
- Restricted to low-subsonic flow conditions.
- Only the first five structural vibration modes are retained.
- No explicit consideration of aeroelastic divergence.
- No nonlinear post-flutter response analysis.
- No direct simulation of limit cycle oscillations.
- No explicit structural stress constraints in the presented optimization formulations.
- No explicit structural buckling constraints.
- No explicit fiber steering curvature constraints.
- No manufacturing constraints ensuring continuous fiber paths.
- Topology optimization is restricted to the external composite plies.
- Fiber orientation and topology optimization are performed sequentially rather than simultaneously.
- AOMFD neglects eigenvector variations during flutter sensitivity perturbations.
- The topology optimization uses a structural eigenvalue constraint rather than a direct flutter velocity constraint.
- The mode-tracking strategy may become inadequate for more complex structures.
- The continuation method does not guarantee convergence to a global optimum.

The authors recommend more sophisticated mode-tracking methodologies based on the Modal Assurance Criterion (MAC) for complex structural configurations.

## Key Figures and Tables

- **Figure 1 (p. 669):** Optimization workflow for fixed structural eigenvalue maximization.
- **Figure 2 (p. 670):** Repeated eigenvalues and structural mode switching during torsional eigenvalue optimization.
- **Figure 3 (p. 671):** AOMFD optimization workflow.
- **Figure 4 (p. 673):** Physical flat-plate model, structural finite element mesh, and aerodynamic panel discretization.
- **Figure 5 (p. 673):** Baseline VGF diagram for the unsymmetric laminate.
- **Figure 6 (p. 673):** Structural vibration modes and flutter mode.
- **Figure 7 (p. 673):** Convergence history of fixed eigenvalue maximization.
- **Figure 8 (p. 673):** Optimized fiber orientations for the unsymmetric laminate.
- **Figure 9 (p. 674):** VGF diagram following fixed eigenvalue optimization.
- **Figure 10 (p. 674):** VGF diagram following AOMFD optimization.
- **Figure 11 (p. 674):** Optimized fiber orientation distribution using AOMFD.
- **Figure 12 (p. 674):** Eigenvalue optimization convergence for the symmetric laminate.
- **Figure 13 (p. 675):** Comparison of optimized fiber orientations for the symmetric laminate.
- **Figure 14 (p. 675):** Flutter performance of the optimized symmetric laminates.
- **Figure 15 (p. 676):** Sequential eigenvalue maximization and topology optimization convergence.
- **Figure 16 (p. 676):** Baseline and optimized flutter characteristics following combined optimization.
- **Figure 17 (p. 676):** Final material topology and fiber orientation distributions.
- **Table 1 (p. 672):** Composite material properties.
- **Table 2 (p. 674):** Computational cost comparison between fixed eigenvalue optimization and AOMFD.

## Conclusions

> [!success] Principal Takeaway
> Aeroelastic stability can be improved through structural optimization by strategically modifying material anisotropy and material distribution. Maximizing structural eigenvalues associated with flutter-critical vibration modes provides a computationally attractive alternative to direct flutter optimization. Combining fiber orientation optimization with density-based topology optimization enables significant structural mass reduction while retaining improved aeroelastic stability.

The paper establishes the following principles:

1. Structural eigenvalue optimization can serve as an effective surrogate for flutter improvement in appropriately characterized aeroelastic systems.

2. Spatially varying fiber orientations provide significant control over structural vibration characteristics without changing structural mass.

3. Adaptive identification of flutter-sensitive structural eigenvalues improves the effectiveness of eigenvalue-based aeroelastic tailoring.

4. Density-based topology optimization provides additional opportunities for structural mass reduction while maintaining prescribed dynamic characteristics.

5. Structural mode switching and aeroelastic mode switching must be treated as distinct numerical phenomena.

6. Eigenvalue-based optimization must be accompanied by aeroelastic stability analysis to verify the actual flutter performance.

## Related Concepts

- [[Aeroelastic Tailoring]]
- [[Passive Aeroelastic Tailoring]]
- [[Topology Optimization]]
- [[Structural Optimization]]
- [[Composite Structures]]
- [[Variable Stiffness Composites]]
- [[Fiber Steering]]
- [[Tow Steering]]
- [[Flutter]]
- [[Aeroelastic Stability]]
- [[Bending Torsion Coupling]]
- [[Eigenvalue Optimization]]
- [[Eigenvalue Sensitivity Analysis]]
- [[Repeated Eigenvalues]]
- [[Mode Switching]]
- [[Modal Assurance Criterion]]
- [[Modal Reduction]]
- [[Doublet Lattice Method]]
- [[ZAERO]]
- [[ZONA 6]]
- [[First Order Shear Deformation Theory]]
- [[Classical Lamination Theory]]
- [[SIMP]]
- [[Sequential Linear Programming]]
- [[Continuation Method]]
- [[Fluid Structure Interaction]]
- [[Multidisciplinary Design Optimization]]

## Related References

### Foundational Aeroelastic Tailoring

- Krone, N. J. J. (1975). Divergence elimination with advanced composites. AIAA Paper 75-1009.

- Weisshaar, T. A. (1980). Divergence of forward swept composite wings. Journal of Aircraft, 17(6), 442–448.

- Hertz, T. J., Shirk, M. H., Ricketts, R. H., and Weisshaar, T. A. (1981). Aeroelastic tailoring with composites applied to forward swept wings. Flight Dynamics Laboratory Technical Report.

- Tripplet, W. E. (1980). Aeroelastic tailoring studies in fighter aircraft design. Journal of Aircraft, 17(7), 508–513.

### Aeroelastic Topology Optimization

- Maute, K., Nikbay, M., and Farhat, C. (2002). Conceptual layout of aeroelastic wing structures by topology optimization. AIAA Paper 2002-1480.

- Maute, K., and Allen, M. (2004). Conceptual design of aeroelastic structures by topology optimization. Structural and Multidisciplinary Optimization, 27, 27–42.

- Stanford, B., and Ifju, P. (2009). Aeroelastic topology optimization of membrane structures for micro air vehicles. Structural and Multidisciplinary Optimization, 38, 301–316.

### Eigenvalue Optimization and Sensitivities

- Ojalvo, I. U. (1988). Efficient computation of modal sensitivities for systems with repeated frequencies. AIAA Journal, 26(3), 361–366.

- Ma, Z. D., Kikuchi, N., and Cheng, H. C. (1995). Topological design for vibrating structures. Computer Methods in Applied Mechanics and Engineering, 121, 259–280.

- Kim, T. S., and Kim, Y. Y. (2000). MAC-based mode-tracking in structural topology optimization. Computers & Structures, 74, 375–383.

- Allemang, R. J. (2003). The modal assurance criterion: Twenty years of use and abuse. Sound and Vibration, 14–21.

### Variable-Stiffness Composite Structures

- Abdalla, M. M., De Breuker, R., and Gürdal, Z. (2007). Aeroelastic tailoring of variable-stiffness slender wings for minimum compliance. International Forum on Aeroelasticity and Structural Dynamics.

- Patil, M. J. (1997). Aeroelastic tailoring of composite box beams.

### Numerical Methods

- Bendsøe, M. P., and Sigmund, O. (2003). Topology Optimization: Theory, Methods, and Applications. Springer.

- Harder, R. L., and Desmarais, R. N. (1972). Interpolation using surface splines. Journal of Aircraft, 9, 189–191.

- Albano, E., and Rodden, W. P. (1969). A doublet-lattice method for calculating lift distributions on oscillating surfaces in subsonic flows. AIAA Journal, 7(2), 279–285.

- Stolpe, M., and Svanberg, K. (2001). On the trajectories of penalization methods for topology optimization. Structural and Multidisciplinary Optimization, 21, 128–139.

## Citation

De Leon, D. M., de Souza, C. E., Fonseca, J. S. O., and da Silva, R. G. A. (2012). Aeroelastic tailoring using fiber orientation and topology optimization. Structural and Multidisciplinary Optimization, 46, 663–677. https://doi.org/10.1007/s00158-012-0790-8

## Critical Reading Notes

- The paper describes AOMFD as flutter velocity optimization, but its implementation adaptively maximizes selected structural eigenvalues rather than evaluating complete flutter velocity gradients.

- The abstract describes topology optimization under a minimum flutter velocity constraint. However, Equation (40) explicitly imposes a minimum structural eigenvalue constraint.

- The fiber orientation and topology optimization procedures are sequential, not simultaneous.

- The authors describe the AOMFD computational time as approximately 50% higher. However, the computational times reported in Table 2 correspond to an increase of approximately 68.9%.

- The description of the prescribed eigenvalue threshold in Section 4.4 is ambiguous because it refers to both eigenvalue and natural frequency. Figure 15 indicates a relatively modest reduction from the previously maximized eigenvalue. The exact threshold should be clarified before reproducing the optimization.

- Percentage improvements in this note are calculated from the numerical values reported in the paper.

- The natural frequency sensitivity expression and the expanded interpretation of the density-based eigenvalue sensitivity are mathematical consequences of the general eigenvalue sensitivity formulation, included here for completeness.