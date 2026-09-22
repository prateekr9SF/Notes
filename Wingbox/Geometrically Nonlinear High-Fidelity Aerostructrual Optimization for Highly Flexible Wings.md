## Paper summary

**Title:** _Geometrically Nonlinear High-Fidelity Aerostructural Optimization for Highly Flexible Wings_  
**Authors:** Alasdair C. Gray, Graeme J. Kennedy, and Joaquim R. R. A. Martins  
**Journal:** _Structural and Multidisciplinary Optimization_, Volume 69, Article 6  
**Published:** December 9, 2025  
**DOI:** 10.1007/s00158-025-04181-x

## Overview

This paper presents what the authors describe as the first simultaneous optimization of wing aerodynamic shape and structural sizing using:

- RANS computational fluid dynamics;
    
- a detailed built-up shell finite-element model;
    
- geometrically nonlinear structural analysis;
    
- geometrically nonlinear load and displacement transfer;
    
- fully coupled adjoint derivatives;
    
- large-scale gradient-based optimization.
    

The demonstration problem is a highly flexible, high-aspect-ratio composite wing representative of a Boeing 717-class single-aisle aircraft. The optimization contains:

- **547 design variables**;
    
- **1,277 constraints**;
    
- a CFD mesh with approximately **970,000 cells**;
    
- a structural model with **71,200 shell elements** and **419,778 degrees of freedom**;
    
- cruise, +2.5g pull-up, and −1g push-down conditions.
    

The central result is nuanced. Even when the optimized wing reaches an aspect ratio above 19 and deflections exceeding 30% of the semispan, geometric nonlinearity has very little influence on:

- optimized planform;
    
- aerodynamic efficiency;
    
- fuel burn;
    
- passive load alleviation;
    
- overall aircraft mass.
    

However, it has a major effect on the **internal structural loads**. Linear structural analysis fails to capture Brazier-induced cross-sectional deformation and produces a wingbox that becomes structurally infeasible when evaluated using the nonlinear model.

The main conclusion is therefore:

> Linear structural analysis may be sufficient to identify a useful wing planform and aerodynamic–structural trade-off for the static conditions studied, but geometrically nonlinear analysis is required for reliable structural sizing.

# Motivation

Increasing wing aspect ratio reduces induced drag and can improve aircraft fuel efficiency. Over the last five decades, the aspect ratios of commercial-aircraft wings have increased by approximately 50%, enabled by:

- advanced composite materials;
    
- passive aeroelastic tailoring;
    
- maneuver- and gust-load alleviation;
    
- improved computational design tools.
    

As aspect ratio increases, the wing becomes increasingly flexible. The aerodynamic load changes the wing’s geometry, which alters the aerodynamic pressure distribution and structural response. This creates strong aerostructural coupling.

High-fidelity multidisciplinary design optimization is useful because it can simultaneously choose:

- external aerodynamic shape;
    
- planform dimensions;
    
- structural panel sizing;
    
- stiffener dimensions;
    
- twist distribution;
    
- operating angle of attack.
    

However, the physical models must contain the phenomena that constrain a real aircraft. Otherwise, the optimizer can exploit omissions in the analysis and produce an apparently optimal but physically infeasible design.

The paper identifies two key modeling requirements for highly flexible wings:

1. RANS CFD and detailed finite-element models are needed to predict the trade between transonic cruise drag, structural mass, and failure.
    
2. Geometrically nonlinear structural analysis is needed because large deformation invalidates the assumptions used by conventional linear finite-element analysis.
    

# Literature review and research gap

The literature review organizes previous aerostructural methods according to aerodynamic fidelity, structural fidelity, and the types of design variables included.

## Nonlinear aeroelastic optimization with lower-fidelity models

Several existing frameworks already support geometrically nonlinear aeroelastic optimization:

- PROTEUS;
    
- UM/NAST;
    
- NeoCASS;
    
- FEMWET;
    
- various nonlinear beam and panel-method frameworks.
    

These tools generally couple nonlinear beam models to:

- strip theory;
    
- vortex-lattice methods;
    
- inviscid panel methods;
    
- quasi-three-dimensional aerodynamic methods.
    

Their relatively low cost makes it possible to include complex constraints such as:

- flutter;
    
- gust response;
    
- fatigue;
    
- control effectiveness;
    
- load alleviation.
    

However, low-fidelity aerodynamic models cannot represent transonic viscous flow and shock behavior with the same predictive capability as RANS CFD. Beam models also cannot resolve detailed local loads within skins, spars, ribs, and stiffeners.

## Gomes and Palacios

The authors specifically discuss the work of Gomes and Palacios, who coupled RANS CFD in SU2 to a geometrically and materially nonlinear continuum finite-element model for wing topology optimization.

That work demonstrated a high-fidelity nonlinear aerostructural topology-optimization capability, but the present paper identifies two limitations:

- only the internal structure was optimized at a single flight condition;
    
- the use of solid continuum elements is computationally expensive for representing practical thin-shell aircraft structures.
    

The current work instead uses a built-up shell wingbox and simultaneously optimizes external wing geometry and structural sizing.

## FEMWET

FEMWET couples:

- a geometrically nonlinear composite beam;
    
- vortex-lattice aerodynamics for lift and induced drag;
    
- two-dimensional viscous and compressible section analysis.
    

This allows simultaneous optimization of wing planform, airfoil shape, and structure. It has been used for strut-braced and twin-fuselage configurations.

The paper recognizes FEMWET as an important advance because it includes viscous and compressible effects at much lower cost than RANS. Nevertheless, its aerodynamic and structural models remain less detailed than RANS CFD coupled to a built-up shell model.

## Previous linear high-fidelity frameworks

The state of the art before this paper largely consisted of RANS CFD coupled to geometrically linear shell finite-element models.

Examples include:

- MACH;
    
- DLR high-fidelity aerostructural frameworks;
    
- nested NASTRAN–Hypersizer approaches;
    
- flutter-constrained optimization using frequency-domain CFD;
    
- multidisciplinary frameworks incorporating propulsion and structural loads.
    

MACH has previously enabled aerostructural optimization with approximately 10310^3 design variables, approximately 10310^3 constraints, and approximately ten flight conditions. It has been used to study technologies such as:

- tow-steered composites;
    
- morphing wings;
    
- maneuver-load alleviation;
    
- high-aspect-ratio planforms.
    

The gap was that no previous framework had simultaneously combined all of the following:

- RANS aerodynamics;
    
- built-up geometrically nonlinear shell structures;
    
- simultaneous aerodynamic-shape and structural-sizing optimization;
    
- coupled adjoint gradients;
    
- large-scale constrained optimization.
    

This paper is intended to close that gap.

# Sources of geometric nonlinearity

The paper discusses several mechanisms that become important as wing flexibility increases.

## Large rotations

Shells and beams have high in-plane stiffness but much lower out-of-plane stiffness. Large bending deformation rotates their stiff structural directions. The equilibrium must therefore be computed in the deformed configuration.

## Stress stiffening

In-plane stress changes the effective out-of-plane stiffness:

- tensile stress can stiffen the structure;
    
- compressive stress can reduce stiffness and promote buckling.
    

This effect cannot be represented consistently by a purely linear structural model.

## Follower forces

Aerodynamic pressure remains normal to the wing surface as the wing deforms. The direction and moment arm of the aerodynamic forces therefore depend on the deformed shape.

## Drag–torsion coupling

When a wing bends significantly, the outboard wing may lie far above the root. Chordwise aerodynamic forces, including drag or locally forward-directed forces, can then generate substantial torsional moments because of this vertical offset.

This coupling can alter:

- static trim;
    
- twist distribution;
    
- load distribution;
    
- flutter behavior.
    

## Brazier effect

The Brazier effect is particularly important in this paper.

When a thin-walled wingbox bends, axial tension and compression in its skins generate inward crushing loads. These loads tend to flatten the cross-section.

The resulting deformation introduces:

- crushing loads in the ribs;
    
- local bending of the skins near ribs;
    
- additional bending in the spars;
    
- reduced buckling and stiffener-crippling margins.
    

A geometrically linear shell formulation cannot capture these loads because it evaluates equilibrium using the undeformed cross-section.

# Computational framework

## Structural analysis: TACS

The structural model is solved using TACS, a parallel finite-element library designed for large, poorly conditioned thin-shell systems.

The authors implement several new capabilities in TACS:

- a geometrically nonlinear shell element;
    
- quadratic rotation parameterization;
    
- a nonlinear static solver;
    
- predictor–corrector continuation;
    
- adaptive convergence requirements for the linear subproblems;
    
- energy-minimization procedures for restarting nonlinear solutions;
    
- a stiffened-composite-shell constitutive model;
    
- analytic adjoint derivatives.
    

The nonlinear shell element is intended to capture moderate rotations typical of highly flexible aircraft wings.

## Structural constitutive model

The wingbox panels are modeled as composite shells with smeared T-shaped stiffeners. The optimizer controls:

- shell thickness;
    
- stiffener thickness;
    
- stiffener height;
    
- panel length consistency variables.
    

The constitutive model considers several failure mechanisms:

- material failure;
    
- skin buckling between stiffeners;
    
- global panel buckling;
    
- stiffener buckling;
    
- stiffener crippling.
    

The optimizer must maintain a factor of safety of 1.5 against the aggregated structural failure criteria.

## Aerodynamic analysis: ADflow

The aerodynamic model uses ADflow, a structured finite-volume CFD solver. The authors solve the RANS equations using the QCR2000 variant of the Spalart–Allmaras turbulence model.

ADflow uses:

- multigrid;
    
- approximate Newton–Krylov;
    
- Newton–Krylov;
    
- discrete-adjoint analysis;
    
- algorithmic differentiation.
    

The discrete adjoint permits gradients to be computed efficiently with respect to hundreds of design variables.

## Multidisciplinary coupling: MPhys and OpenMDAO

The complete aerostructural model is assembled using MPhys and OpenMDAO.

MPhys standardizes the interfaces between:

- ADflow;
    
- TACS;
    
- geometry parameterization;
    
- mesh deformation;
    
- load and displacement transfer;
    
- coupled solvers;
    
- derivative computation.
    

This allows the coupled primal and adjoint systems to be assembled in a modular framework.

## Nonlinear load and displacement transfer

The aerodynamic and structural meshes are non-coincident. The aerodynamic surface contains the complete outer mold line, while the structural model contains only the primary wingbox.

The paper argues that large-deformation transfer must satisfy two additional requirements:

- rotations must be transferred geometrically exactly rather than through a small-angle approximation;
    
- aerodynamic moments must be evaluated using the deformed mesh positions.
    

The authors use the MELD transfer scheme. MELD estimates the rigid transformation of nearby structural nodes and transfers that motion to the aerodynamic surface. Its load transfer is derived from virtual work, making it conservative.

Compared with a conventional rigid-link transfer scheme, MELD correctly represents:

- large rigid rotations;
    
- deformed aerodynamic geometry;
    
- deformation-dependent moment arms;
    
- nonlinear follower-force effects.
    

## Coupled solution methods

The primal aerostructural system is solved using partitioned nonlinear block Gauss–Seidel iteration with Aitken acceleration.

Within each coupling cycle:

- the structural problem is converged tightly;
    
- the aerodynamic problem is initially converged more loosely;
    
- aerodynamic loads and structural displacements are exchanged;
    
- iterations continue until coupled equilibrium is reached.
    

The coupled adjoint system is solved using FGMRES. A linear block Gauss–Seidel sweep, containing approximate aerodynamic and structural adjoint solves, is used as a preconditioner.

## Optimization algorithm

The optimization uses SNOPT, a sparse sequential quadratic programming method, through pyOptSparse.

# Benchmark wing

The test case is the simple transonic wing benchmark, based approximately on the Boeing 717 high-gross-weight configuration.

## Baseline planform

|Quantity|Baseline value|
|---|--:|
|Semispan|14 m|
|Root chord|5 m|
|Tip chord|1.5 m|
|Single-wing area|45.5 m²|
|Mean aerodynamic chord|3.56 m|
|Baseline aspect ratio|approximately 8.6|

The initial outer mold line has:

- a trapezoidal planform;
    
- an untwisted RAE 2822 section;
    
- a side-of-body break at 1.5 m semispan.
    

The wingbox contains:

- upper and lower skins;
    
- front and rear spars;
    
- 23 ribs;
    
- stiffened composite panels.
    

Outboard of the side-of-body break, the wingbox extends approximately from 15% to 65% chord.

## Aerodynamic mesh

The structured multiblock mesh contains approximately 970,000 cells. The near-wall resolution provides y+<0.5y^+<0.5 over most of the wing at cruise.

## Structural mesh

The wingbox model contains:

- 71,200 quadrilateral shell elements;
    
- 419,778 structural degrees of freedom;
    
- composite skins, spars, ribs, and smeared stiffeners.
    

The composite density is 1550 kg/m³. The skins and stiffeners use a laminate biased toward the 0° direction, while the spars and ribs use a more nearly balanced laminate.

# Flight conditions

Three coupled aerostructural conditions are included:

|Condition|Altitude|Mach|Load factor|
|---|--:|--:|--:|
|Cruise|10,400 m|0.770|1g|
|Pull-up maneuver|Sea level|0.458|+2.5g|
|Push-down maneuver|Sea level|0.458|−1g|

An independent angle of attack is optimized for each condition to satisfy the corresponding lift requirement.

# Optimization formulation

## Objective

The objective is to minimize mission fuel burn. The calculation uses:

- cruise lift-to-drag ratio;
    
- wing and aircraft mass;
    
- nominal mission range;
    
- climb contribution;
    
- engine thrust-specific fuel consumption;
    
- reserve fuel;
    
- available wingbox fuel volume.
    

## Design variables

The **547 design variables** include:

|Variable group|Number|
|---|--:|
|Shell thicknesses|111|
|Stiffener thicknesses|111|
|Stiffener heights|111|
|Panel-length variables|111|
|Angles of attack|3|
|Section twists|5|
|Airfoil-shape perturbations|91|
|Chord variables|2|
|Span variable|1|
|Sweep/tip-shear variable|1|

Thus, the optimizer simultaneously modifies the wing’s aerodynamic shape, planform, twist, and internal structural sizing.

## Constraints

The **1,277 constraints** include:

- material- and buckling-failure constraints;
    
- minimum factor of safety of 1.5;
    
- lift equality constraints at all flight conditions;
    
- adjacency limits on structural dimensions;
    
- minimum skin and stiffener thicknesses;
    
- stiffener aspect-ratio limits;
    
- minimum stiffener flange dimensions;
    
- panel-length consistency;
    
- minimum leading-edge radius;
    
- minimum spar height;
    
- minimum trailing-edge thickness;
    
- maximum wing loading;
    
- adequate fuel-storage volume.
    

Failure values are aggregated using multiple levels of KS functions, reducing the number of expensive coupled adjoint solutions.

The optimization does not vary composite ply fractions. The authors explain that manufacturable laminate optimization would require additional variables and complex blending and continuity constraints.

# Derivative verification

The coupled adjoint derivatives are compared against central finite differences for:

- lift coefficient;
    
- structural strength ratio;
    
- sweep;
    
- structural-sizing perturbations;
    
- angle of attack.
    

The maximum reported disagreement is approximately **0.03%**, while the smallest is approximately **0.00005%**. Similar accuracy is obtained for the linear and nonlinear formulations.

This verification is important because errors in coupled derivatives can prevent convergence or create misleading differences between the optimized designs.

# Optimization results

The authors perform two optimizations:

1. **Linear design:** geometrically linear structural model and linearized transfer.
    
2. **Nonlinear design:** geometrically nonlinear shell model and exact nonlinear MELD transfer.
    

Both optimizations reach feasibility and reduce the first-order optimality metric by more than three orders of magnitude.

## Computational expense

Both cases use 320 Intel Xeon Gold cores.

|Formulation|Optimization time|
|---|--:|
|Linear|110.6 hours|
|Geometrically nonlinear|189.6 hours|

The nonlinear formulation therefore increases the total optimization time substantially—by approximately 1.25–2 times, depending on solver behavior.

Both optimizations require approximately 1,000 SNOPT major iterations.

# Optimized planforms

Both optimizers make similar changes:

- semispan increases from 14 m to approximately 22 m;
    
- root and tip chords decrease;
    
- aspect ratio increases from approximately 8.6 to above 19;
    
- the maximum-wing-loading constraint becomes active.
    

|Quantity|Linear design|Nonlinear design|
|---|--:|--:|
|Semispan|21.81 m|22.04 m|
|Aspect ratio|19.21|19.53|
|Root chord|3.84 m|3.86 m|
|Tip chord|0.78 m|0.74 m|
|Leading-edge sweep|31.52°|31.12°|
|Wing area|49.53 m²|49.73 m²|
|Cruise L/DL/D|19.35|19.39|

Relative to the linear design, the nonlinear design has:

- approximately 1% greater span;
    
- approximately 1.6% greater aspect ratio;
    
- approximately 0.2% higher lift-to-drag ratio;
    
- approximately 0.4% greater empty weight;
    
- approximately 0.2% greater fuel burn.
    

These differences are very small.

# Wing deformation and aerodynamic performance

Both wings are extremely flexible:

- cruise tip displacement exceeds 20% of semispan;
    
- +2.5g tip displacement exceeds 30% of semispan;
    
- the conclusion reports deflections above 35% of semispan in the optimized cases.
    

When the linear design is evaluated using linear kinematics, bending artificially increases the modeled wing length because projected-span shortening is not captured.

When reanalyzed using the nonlinear formulation:

- the projected cruise span decreases by approximately 2.6%;
    
- the predicted tip displacement becomes similar to that of the nonlinear design;
    
- aircraft lift-to-drag ratio changes very little;
    
- fuel burn increases by only approximately 0.15%.
    

The loss of effective span increases induced drag, but the reduced wetted area lowers skin-friction drag. These effects largely offset each other.

The twist and spanwise lift distributions of the two optimized designs are also similar. The nonlinear optimum introduces approximately 0.5° more washout in part of the wing, but the passive load-alleviation behavior remains almost unchanged.

Thus, for these static flight conditions, large-deformation kinematics do not substantially alter the optimized aerodynamic performance.

# Structural consequences of geometric nonlinearity

This is the most important result.

The linear design satisfies a factor of safety of 1.5 when analyzed using the linear structural model. However, when the same structure is reanalyzed with the geometrically nonlinear model, its safety factors become:

|Component|Intended FOS|Nonlinear FOS of linear design|
|---|--:|--:|
|Lower skin|1.50|1.12|
|Upper skin|1.50|1.34|
|Spars|1.50|0.62|
|Ribs|1.50|0.85|

Therefore, the linearly optimized wing is structurally infeasible.

## Rib crushing

Bending causes the wingbox cross-section to flatten. The ribs resist this deformation and develop substantial crushing loads.

Near the side-of-body region, these loads reduce the rib inter-stiffener buckling factor of safety to approximately **0.85**.

## Lower-skin bending

Between ribs, the cross-section flattens more freely. The difference between deformation at the ribs and between the ribs creates local skin bending.

This induces compressive strains in the lower-skin stiffeners and reduces their crippling factor of safety to approximately **1.12**.

## Spar bending and crippling

Cross-sectional flattening also introduces substantial bending in the front and rear spars. The rear-spar stiffener arrangement experiences particularly high compression, reducing its factor of safety to approximately **0.62**.

These local internal loads are not visible in a beam-level global load comparison and cannot be recovered reliably from a geometrically linear shell solution.

# Structural-mass differences

The nonlinear design requires greater bending stiffness in the ribs, rear spar, and lower skin.

|Component|Linear mass|Nonlinear mass|Change|
|---|--:|--:|--:|
|Ribs|43.9 kg|49.1 kg|+11.8%|
|Spars|69.1 kg|70.8 kg|+2.5%|
|Upper skin|747.0 kg|762.4 kg|+2.1%|
|Lower skin|668.5 kg|698.0 kg|+4.4%|
|**Total wingbox**|**1528.5 kg**|**1580.3 kg**|**+3.4%**|

The ribs show the largest percentage increase because they directly resist Brazier-induced cross-sectional flattening.

Although the local safety-factor errors are severe, the additional structural mass required to correct them is modest at the aircraft level.

# Linear optimization followed by nonlinear resizing

The authors investigate a lower-cost design strategy:

1. optimize wing planform and structure using the linear formulation;
    
2. hold the resulting wing geometry fixed;
    
3. resize the structure using the nonlinear formulation.
    

After nonlinear resizing:

- wingbox mass becomes approximately 1580.8 kg;
    
- the structure satisfies the required safety factors;
    
- fuel burn is only 6.7 kg higher than the fully nonlinear optimum;
    
- this corresponds to approximately **0.06% additional fuel burn**;
    
- the wingbox mass differs from the fully nonlinear optimum by only approximately 0.5 kg.
    

The fuel penalty corresponds to roughly 0.15 drag count, which the paper notes is smaller than the approximate drag associated with two pitot tubes.

This suggests a potentially practical hierarchy:

- use linear high-fidelity aerostructural optimization to obtain the planform and drag–mass trade;
    
- then perform nonlinear structural resizing and verification;
    
- reserve fully nonlinear coupled optimization for problems where nonlinear effects are expected to change the global optimum.
    

However, the authors do not claim this strategy will remain adequate when flutter, gusts, control effectiveness, or other dynamic constraints are included.

# Comparison with previous research

Earlier work by Calderon and coauthors found that geometric nonlinearity produced:

- lighter optimized wings;
    
- improved efficiency;
    
- approximately 5% higher optimum aspect ratio.
    

The current study instead finds:

- a slightly heavier nonlinear design;
    
- nearly unchanged aerodynamic efficiency;
    
- only 1.6% higher optimum aspect ratio.
    

The authors attribute the disagreement primarily to structural-model fidelity.

The earlier work used a nonlinear beam to calculate sectional forces and moments, followed by analytical wingbox sizing. That approach does not resolve cross-sectional flattening and local Brazier stresses.

The present built-up shell model directly resolves:

- rib crushing;
    
- local skin bending;
    
- spar bending;
    
- stiffener crippling.
    

This leads to a more negative structural effect from geometric nonlinearity.

# Limitations

The authors repeatedly warn that the optimized wings are not intended as realistic aircraft design proposals.

Important omitted constraints and disciplines include:

- landing-gear packaging;
    
- aircraft trim;
    
- static stability;
    
- flutter;
    
- gust loading;
    
- control effectiveness;
    
- takeoff and landing performance;
    
- buffet margin;
    
- detailed fuselage-wing load transfer;
    
- fuel inertial relief;
    
- realistic composite stacking sequences;
    
- laminate blending and continuity;
    
- complete manufacturing constraints;
    
- fatigue and damage tolerance.
    

These omissions contribute to the unrealistically high optimized aspect ratios and deflections.

The wing also begins with only 23 ribs and is stretched from a low-aspect-ratio baseline to an aspect ratio above 19. This produces relatively large rib spacing. Since Brazier-induced rib crushing increases with rib spacing, a wingbox designed from the outset for high aspect ratio may experience less severe rib crushing.

The boundary conditions near the fuselage are simplified. The exact reaction-force distribution cannot be represented without modeling the fuselage structure or an equivalent fuselage stiffness.

Only three static operating conditions are included. This prevents generalization to:

- other aircraft configurations;
    
- dynamic response;
    
- gust loads;
    
- flutter;
    
- more realistic multipoint missions;
    
- alternative structural architectures.
    

# Implications for flutter and broader aeroelastic design

Although geometric nonlinearity has little influence on static aerodynamic performance in this problem, the authors emphasize that this should not be interpreted as evidence that it is unimportant generally.

Their previous work found that nonlinear flutter behavior can significantly affect optimization even when wing deflections are only 5–10% of semispan.

Adding more flight conditions and aeroelastic constraints creates additional mechanisms through which nonlinearity can change the optimum. Therefore, a realistic design framework may require mixed-fidelity treatment:

- high-fidelity RANS and shell models for selected static conditions;
    
- condensed or reduced-order nonlinear models for flutter, gusts, and dynamic constraints;
    
- differentiable mappings between the detailed and reduced models.
    

Developing a differentiable condensation procedure that remains valid as wing geometry changes is identified as an important future challenge.

# Main conclusions

The paper makes four major contributions.

1. **New nonlinear structural capability**
    
    The authors implement a geometrically nonlinear shell formulation, nonlinear static solver, and stiffened-composite constitutive model in TACS.
    
2. **Geometrically consistent aerostructural coupling**
    
    TACS is coupled to RANS CFD using MELD, which correctly transfers large rotations and evaluates load-induced moments in the deformed configuration.
    
3. **High-fidelity coupled-adjoint optimization**
    
    The framework performs simultaneous aerodynamic-shape and structural-sizing optimization with 547 design variables and 1,277 constraints.
    
4. **Clarification of where geometric nonlinearity matters**
    
    For this static optimization problem, geometric nonlinearity barely changes the optimal planform, aerodynamic performance, or fuel burn. Its primary effect is on the internal structural load distribution.
    

The linearly designed wing appears feasible under linear analysis but reaches safety factors as low as **0.62** when evaluated nonlinearly. The nonlinear design is approximately **3.4% heavier in wingbox mass**, primarily because the ribs, spars, and lower skin must resist Brazier-induced loads.

Nevertheless, optimizing the geometry linearly and subsequently resizing it nonlinearly increases fuel burn by only **0.06%** relative to full nonlinear optimization.

The paper’s essential message is therefore:

> Geometric nonlinearity may have only a small effect on the global static aerodynamic–structural optimum, while simultaneously having a decisive effect on local structural feasibility.

This distinction is important. A linear model can predict nearly the correct aircraft-level performance while producing an unsafe internal structure.

The paper is available here: [s00158-025-04181-x.pdf](sandbox:/workspace/scratch/ab005ac218af/upload/s00158-025-04181-x.pdf).