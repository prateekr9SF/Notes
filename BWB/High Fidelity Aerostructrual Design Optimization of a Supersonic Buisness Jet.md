---
title: High-Fidelity Aerostructural Design Optimization of a Supersonic Business Jet
authors:
  - Joaquim R. R. A. Martins
  - Juan J. Alonso
  - James J. Reuther
year: 2004
journal: Journal of Aircraft
volume: 41
issue: 3
pages: 523-530
doi: 10.2514/1.11478
tags:
  - MDO
  - AerostructuralOptimization
  - CoupledAdjoint
  - ShapeOptimization
  - StructuralOptimization
  - Aeroelasticity
  - HighFidelity
---

# Martins et al. (2004) – High-Fidelity Aerostructural Design Optimization of a Supersonic Business Jet

**DOI:** https://doi.org/10.2514/1.11478

## TL;DR

> [!abstract] Summary
> This paper presents a high-fidelity aerostructural design optimization framework coupling Euler CFD with finite element structural analysis. A lagged-coupled adjoint method is developed to efficiently compute multidisciplinary sensitivities with respect to aerodynamic shape and structural sizing variables. The methodology is demonstrated on a supersonic business jet, showing that simultaneous aerodynamic and structural optimization produces superior designs compared with conventional sequential optimization. Integrated optimization achieves a 6.4% reduction in drag, a 40.3% reduction in wing structural weight, and a 14.7% increase in aircraft range relative to the baseline configuration.

## Research Motivation

- Conventional aircraft design typically treats aerodynamic and structural optimization sequentially.
- Sequential optimization does not guarantee convergence to the multidisciplinary optimum.
- Low-fidelity aerodynamic and structural models cannot adequately capture complex nonlinear aerodynamic phenomena such as wave drag.
- Supersonic aircraft exhibit significant aerostructural interactions due to their relatively thin and flexible wings.
- High-fidelity multidisciplinary optimization requires computationally efficient sensitivity analysis.
- The aerodynamic optimum is not necessarily the aerostructural optimum.

## Main Contributions

- Development and demonstration of a high-fidelity aerostructural optimization framework.
- Formulation of the lagged-coupled adjoint method.
- Efficient computation of aerodynamic and structural sensitivities with respect to both disciplinary design variable sets.
- Application of Kreisselmeier–Steinhauser (KS) functions for structural stress constraint aggregation.
- Validation of coupled-adjoint sensitivities using complex-step differentiation.
- Quantitative comparison between integrated and sequential aerostructural optimization.

## Numerical Methodology

| Component | Method |
|---|---|
| Aerodynamic solver | SYN107-MB |
| Aerodynamic governing equations | Euler equations |
| Structural solver | FESMEH |
| Structural governing equations | Linear finite element analysis |
| Coupling | Linearly consistent and conservative transfer |
| Sensitivity analysis | Lagged-coupled adjoint |
| Sensitivity validation | Complex-step differentiation |
| Optimizer | NPSOL |
| Stress aggregation | KS function |
| Structural finite elements | 640 |
| Number of spars | 6 |
| Total design variables | 97 |

## Design Parameterization

### Aerodynamic Design Variables

A total of 87 aerodynamic shape design variables are employed:

- 76 wing shape design variables.
- 11 fuselage shape design variables.

The wing is parameterized using six spanwise defining stations with:

- Sectional twist.
- Leading-edge camber.
- Trailing-edge camber.
- Hicks–Henne bump functions on the upper and lower surfaces.

The fuselage is parameterized using:

- Nine streamwise bump functions.
- Nose camber.
- Aft fuselage camber.

Fuselage volume is maintained constant.

### Structural Design Variables

- 10 structural sizing design variables.
- Design variables correspond to grouped upper and lower wing skin thicknesses between adjacent ribs.
- Minimum gauge constraints are imposed.
- Structural topology remains fixed.
- The number and planform locations of spars and ribs remain unchanged.
- Structural member depths may change with modifications to the outer-mold line.

## Optimization Problem

The optimization objective is motivated by the Breguet range equation:

$$
R=\frac{V}{c}\frac{C_L}{C_D}
\ln\left(\frac{W_i}{W_f}\right)
$$

Maximizing aircraft range requires balancing aerodynamic efficiency and structural weight.

The resulting optimization problem is:

$$
\begin{aligned}
\min_{\mathbf{x}}\quad
& I=\alpha C_D+\beta W\\
\text{subject to}\quad
& C_L=C_{L,\mathrm{target}}\\
& KS\geq 0\\
& \mathbf{x}\geq\mathbf{x}_{\min}
\end{aligned}
$$

where:

- $C_D$ is the cruise drag coefficient.
- $W$ is the structural weight.
- $\alpha=10^4$.
- $\beta=3.226\times10^{-3}$.

The weighting coefficients are obtained from a mission analysis establishing that one drag count is equivalent to 310 lb of aircraft empty weight.

$$
\frac{\alpha}{\beta}\approx3.1\times10^6
$$

### Flight Conditions

| Parameter | Value |
|---|---:|
| Design Mach number | 1.5 |
| Cruise lift coefficient | 0.1 |
| Maneuver lift coefficient | 0.2 |

The drag objective is evaluated at the cruise condition, while structural stress constraints are evaluated at the maneuver condition.

The lift constraint is enforced by adjusting the angle of attack within the aerostructural solver.

## Aerostructural Coupling

The aerodynamic and structural governing equations are expressed as:

$$
\mathbf{A}(\mathbf{x},\mathbf{w},\mathbf{u})=0
$$

$$
\mathbf{S}(\mathbf{x},\mathbf{w},\mathbf{u})=0
$$

where:

- $\mathbf{x}$ is the design variable vector.
- $\mathbf{w}$ is the aerodynamic state vector.
- $\mathbf{u}$ is the structural displacement vector.
- $\mathbf{A}$ is the aerodynamic residual vector.
- $\mathbf{S}$ is the structural residual vector.

The structural governing equations are:

$$
\mathbf{S}=\mathbf{K}\mathbf{u}-\mathbf{f}=0
$$

The aerodynamic solution provides surface pressure loads to the structural solver. The structural solver computes elastic displacements, which are transferred back to the aerodynamic mesh.

This process is repeated to obtain a coupled aeroelastic equilibrium.

## Coupled Adjoint Method

The coupled residual vector is defined as:

$$
\mathbf{R}=
\begin{bmatrix}
\mathbf{A}\\
\mathbf{S}
\end{bmatrix}
$$

The corresponding state vector is:

$$
\mathbf{y}=
\begin{bmatrix}
\mathbf{w}\\
\mathbf{u}
\end{bmatrix}
$$

The general adjoint equation is:

$$
\left(
\frac{\partial\mathbf{R}}{\partial\mathbf{y}}
\right)^T
\boldsymbol{\Psi}
=
-\left(
\frac{\partial I}{\partial\mathbf{y}}
\right)^T
$$

For the aerostructural system, this becomes:

$$
\begin{bmatrix}
\frac{\partial\mathbf{A}}{\partial\mathbf{w}} &
\frac{\partial\mathbf{A}}{\partial\mathbf{u}}\\
\frac{\partial\mathbf{S}}{\partial\mathbf{w}} &
\frac{\partial\mathbf{S}}{\partial\mathbf{u}}
\end{bmatrix}^{T}
\begin{bmatrix}
\boldsymbol{\psi}\\
\boldsymbol{\phi}
\end{bmatrix}
=
-
\begin{bmatrix}
\left(\frac{\partial I}{\partial\mathbf{w}}\right)^T\\
\left(\frac{\partial I}{\partial\mathbf{u}}\right)^T
\end{bmatrix}
$$

where:

- $\boldsymbol{\psi}$ is the aerodynamic adjoint vector.
- $\boldsymbol{\phi}$ is the structural adjoint vector.

### Physical Interpretation of the Coupled Jacobian

| Jacobian term | Physical interpretation |
|---|---|
| $\partial\mathbf{A}/\partial\mathbf{w}$ | Aerodynamic residual sensitivity to flow variables |
| $\partial\mathbf{A}/\partial\mathbf{u}$ | Aerodynamic residual sensitivity to structural deformation |
| $\partial\mathbf{S}/\partial\mathbf{w}$ | Structural residual sensitivity to aerodynamic loading |
| $\partial\mathbf{S}/\partial\mathbf{u}$ | Structural stiffness matrix for the linear structural model |

The off-diagonal Jacobian terms account for the interaction between aerodynamics and structures.

Neglecting these terms eliminates the multidisciplinary contributions to the sensitivities.

### Lagged-Coupled Adjoint Method

Rather than directly factorizing the complete coupled Jacobian, the aerodynamic and structural adjoint equations are solved iteratively using lagged adjoint variables:

$$
\left(
\frac{\partial\mathbf{A}}{\partial\mathbf{w}}
\right)^T
\boldsymbol{\psi}^{k+1}
=
-\left(
\frac{\partial I}{\partial\mathbf{w}}
\right)^T
-
\left(
\frac{\partial\mathbf{S}}{\partial\mathbf{w}}
\right)^T
\boldsymbol{\phi}^{k}
$$

$$
\left(
\frac{\partial\mathbf{S}}{\partial\mathbf{u}}
\right)^T
\boldsymbol{\phi}^{k+1}
=
-\left(
\frac{\partial I}{\partial\mathbf{u}}
\right)^T
-
\left(
\frac{\partial\mathbf{A}}{\partial\mathbf{u}}
\right)^T
\boldsymbol{\psi}^{k}
$$

This procedure is equivalent to a block-Jacobi iterative solution of the coupled adjoint equations.

Once the adjoint variables have converged, the total multidisciplinary sensitivity is evaluated as:

$$
\frac{dI}{d\mathbf{x}}
=
\frac{\partial I}{\partial\mathbf{x}}
+
\boldsymbol{\psi}^{T}
\frac{\partial\mathbf{A}}{\partial\mathbf{x}}
+
\boldsymbol{\phi}^{T}
\frac{\partial\mathbf{S}}{\partial\mathbf{x}}
$$

> [!important] Computational Advantage
> The coupled adjoint equations need to be solved only once for each function of interest. Consequently, the dominant computational cost of sensitivity analysis is practically independent of the number of design variables, making the methodology attractive for large-scale gradient-based multidisciplinary optimization.

## Structural Stress Constraint Aggregation

Individual finite element stress constraints are defined as:

$$
g_m=1-\frac{\sigma_m}{\sigma_y}\geq0
$$

where:

- $\sigma_m$ is the element von Mises stress.
- $\sigma_y$ is the material yield stress.

The individual stress constraints are aggregated using the Kreisselmeier–Steinhauser function:

$$
KS=-\frac{1}{\rho}
\ln\left(
\sum_{m=1}^{N_e}\exp(-\rho g_m)
\right)
$$

where:

- $\rho$ is the aggregation parameter.
- $N_e$ is the number of aggregated elements.

The aggregated constraint is imposed as:

$$
KS\geq0
$$

The KS function provides a conservative lower-bound approximation to the minimum individual constraint.

### Advantages

- Reduces thousands of local stress constraints to a small number of aggregated constraints.
- Reduces the number of required adjoint solutions.
- Facilitates large-scale gradient-based optimization.
- Provides a differentiable approximation to the critical stress constraint.

## Sensitivity Validation

The coupled-adjoint sensitivities are validated against complex-step differentiation.

| Function | Design variables | Average relative error |
|---|---|---:|
| Drag coefficient | Aerodynamic shape | 3.5% |
| Drag coefficient | Structural thickness | 1.6% |
| KS stress function | Aerodynamic shape | 2.9% |
| KS stress function | Structural thickness | 1.6% |

### Key Observations

- Coupled-adjoint sensitivities agree closely with complex-step derivatives.
- The authors report an overall average relative error of approximately 2%.
- Aerodynamic sensitivities computed with frozen structural displacements can have incorrect magnitudes and signs.
- Structural sensitivities computed using fixed aerodynamic loads differ from fully coupled sensitivities.
- Internal structural sizing variables exhibit nonzero drag sensitivities despite not directly modifying the jig outer-mold line.
- Structural sizing affects aerodynamic performance through stiffness-dependent elastic deformation.

> [!warning] Importance of Coupled Sensitivities
> Neglecting multidisciplinary interactions during sensitivity analysis can produce incorrect optimization search directions, even when the baseline aerodynamic and structural states have been obtained from a coupled analysis.

## Optimization Results

| Parameter | Baseline | Sequential | Integrated |
|---|---:|---:|---:|
| Drag counts | 73.95 | 69.92 | 69.22 |
| Wing structural weight (lb) | 9,285 | 6,567 | 5,546 |
| Zero-fuel weight (lb) | 47,500 | 44,782 | 43,761 |
| Range (nmi) | 6,420 | 7,137 | 7,361 |
| Maximum stress/yield stress | 0.87 | 0.99 | 0.98 |
| KS function | 0.115 | -0.00901 | -0.000268 |

### Integrated Optimization Improvements

Relative to the baseline:

- Drag reduction: **6.4%**.
- Wing structural weight reduction: **40.3%**.
- Zero-fuel weight reduction: **7.9%**.
- Aircraft range increase: **14.7%**.
- Absolute range increase: **941 nautical miles**.

Relative to sequential optimization:

- Additional drag reduction: **1.0%**.
- Additional wing structural weight reduction: **15.5%**.
- Additional aircraft range increase: **3.1%**.
- Absolute range improvement: **224 nautical miles**.

### Computational Performance

- Near-convergence achieved after 43 major optimization iterations.
- A total of 50 major iterations were performed.
- Approximately 20 hours of wall-clock time.
- Computations performed using 18 processors on an SGI Origin 3000 system.

## Integrated vs. Sequential Optimization

### Sequential Optimization

The conventional approach consists of:

1. Aerodynamic shape optimization with artificial geometric thickness constraints.
2. Structural sizing optimization with a fixed outer-mold line and prescribed maneuver loads.
3. Aerostructural analysis of the resulting configuration.

A total of 30 geometric thickness constraints are imposed during aerodynamic shape optimization to prevent excessive thinning of the wing box.

### Integrated Optimization

Aerodynamic shape and structural sizing variables are optimized simultaneously while accounting for aerostructural interactions in both the analysis and sensitivity calculations.

### Findings

- Integrated optimization achieves lower drag and lower structural weight.
- Artificial thickness constraints restrict the design space available to sequential optimization.
- Sequential optimization cannot guarantee satisfaction of the aggregated stress constraint after aerodynamic and structural interactions are considered.
- Integrated optimization provides a more favorable trade-off between aerodynamic performance and structural efficiency.
- Both optimized designs satisfy the reported individual maximum stress limit, despite slightly negative aggregated KS values.

## Important Physical Insights

### Aerodynamic vs. Aerostructural Optimum

The aerodynamic optimum for minimum induced drag under classical subsonic lifting-line assumptions corresponds to an elliptical spanwise lift distribution.

However, the aerostructural optimum may exhibit a more inboard-loaded lift distribution.

Unloading the outboard wing:

- Reduces wing root bending moments.
- Reduces structural stresses.
- Enables reductions in structural weight.
- May increase induced drag.
- Can nevertheless improve overall aircraft range.

Figure 1 illustrates this conceptual trade-off.

### Structural Influence on Aerodynamics

Structural sizing variables influence:

- Structural stiffness.
- Elastic wing deformation.
- Aerodynamic pressure distribution.
- Aerodynamic drag.

Consequently, structural design variables must be included in aerodynamic sensitivity calculations.

### Aerodynamic Influence on Structures

Aerodynamic shape modifications influence:

- Aerodynamic load distribution.
- Structural geometry.
- Structural stresses.
- Required structural sizing.
- Structural weight.

Consequently, aerodynamic design variables must be included in structural sensitivity calculations.

### Fuselage Shape Optimization

Approximately half of the drag improvement obtained through integrated optimization is attributed to fuselage shape modifications.

Adding forward and aft fuselage camber distributes lift more uniformly in the streamwise direction, reducing lift-dependent wave drag.

## Limitations

- Inviscid Euler aerodynamic analysis.
- Linear structural mechanics.
- Fixed structural topology.
- Fixed wing planform.
- Structural optimization restricted to skin thickness variables.
- Only one structural maneuver load condition.
- No dynamic aeroelastic constraints.
- No flutter constraints.
- No explicit buckling constraints.
- Nacelles, diverters, and empennage are not included in the optimization.
- Comparison is restricted to one cycle of sequential optimization.
- The final integrated design exhibits a slightly negative KS value, although individual element stresses remain below the material yield stress.

The optimization is presented primarily as a proof-of-concept demonstration of the coupled-adjoint methodology rather than a complete aircraft design exercise.

## Key Figures and Tables

- **Figure 1:** Comparison between aerodynamic and aerostructural optimum lift distributions.
- **Figure 4:** Schematic representation of the coupled aerostructural governing equations.
- **Figure 5:** High-fidelity aerodynamic mesh and internal wing structural model.
- **Figures 6–9:** Validation of coupled-adjoint sensitivities against complex-step derivatives.
- **Figure 10:** Convergence history of integrated aerostructural optimization.
- **Figures 11–12:** Comparison of baseline and optimized aerodynamic and structural solutions.
- **Table 1:** Quantitative comparison between integrated and sequential optimization.

## Conclusions

> [!success] Principal Takeaway
> High-fidelity aerostructural optimization requires simultaneous consideration of aerodynamic shape, structural sizing, and their mutual interactions. The coupled-adjoint method provides an efficient mechanism for computing accurate multidisciplinary sensitivities, enabling large-scale gradient-based optimization. The integrated optimization framework produces a lighter, lower-drag aircraft with greater range than conventional sequential optimization.

The paper establishes three fundamental principles:

1. The aerodynamic optimum is not necessarily the multidisciplinary optimum.
2. Accurate multidisciplinary sensitivities are essential for coupled design optimization.
3. Adjoint-based sensitivity analysis enables high-fidelity optimization with large numbers of design variables.

## Related Concepts

- [[Multidisciplinary Design Optimization]]
- [[Aerostructural Optimization]]
- [[Aerodynamic Shape Optimization]]
- [[Structural Sizing Optimization]]
- [[Coupled Adjoint Method]]
- [[Discrete Adjoint Method]]
- [[Global Sensitivity Equations]]
- [[Fluid Structure Interaction]]
- [[Kreisselmeier–Steinhauser Function]]
- [[Complex Step Differentiation]]
- [[Breguet Range Equation]]
- [[Gradient Based Optimization]]

## Related References

- Sobieszczanski-Sobieski, J. (1990). Sensitivity of Complex, Internally Coupled Systems. AIAA Journal, 28(1), 153–160.

- Sobieszczanski-Sobieski, J., and Haftka, R. T. (1997). Multidisciplinary Aerospace Design Optimization: Survey of Recent Developments. Structural Optimization, 14, 1–23.

- Maute, K., Nikbay, M., and Farhat, C. (2001). Coupled Analytical Sensitivity Analysis and Optimization of Three-Dimensional Nonlinear Aeroelastic Systems. AIAA Journal, 39(11), 2051–2061.

- Martins, J. R. R. A. (2002). A Coupled-Adjoint Method for High-Fidelity Aero-Structural Optimization. Ph.D. Dissertation, Stanford University.

- Reuther, J., Alonso, J. J., Martins, J. R. R. A., and Smith, S. C. (1999). A Coupled Aero-Structural Optimization Method for Complete Aircraft Configurations. AIAA Paper 99-0187.

## Citation

Martins, J. R. R. A., Alonso, J. J., and Reuther, J. J. (2004). High-Fidelity Aerostructural Design Optimization of a Supersonic Business Jet. Journal of Aircraft, 41(3), 523–530. https://doi.org/10.2514/1.11478