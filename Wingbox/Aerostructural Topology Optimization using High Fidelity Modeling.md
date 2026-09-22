## Paper summary

**Title:** _Aerostructural Topology Optimization Using High Fidelity Modeling_  
**Authors:** Pedro Gomes and Rafael Palacios  
**Journal:** _Structural and Multidisciplinary Optimization_, Volume 65, Article 137, 2022  
**DOI:** 10.1007/s00158-022-03234-9

## Overview

This paper investigates density-based topology optimization of very flexible wings using a substantially higher-fidelity aerostructural model than most earlier studies.

The framework combines:

- RANS computational fluid dynamics;
    
- geometrically nonlinear finite-element analysis;
    
- strongly coupled fluid–structure interaction;
    
- deforming CFD meshes;
    
- two-material SIMP topology optimization;
    
- coupled discrete-adjoint sensitivities;
    
- gradient-based optimization;
    
- algorithmic differentiation;
    
- Newton–Krylov and Krylov-adjoint methods.
    

The study asks whether the internal material distribution of a flexible wing can be designed to recover a target lift after the wing material is made substantially more flexible.

The optimizer succeeds by manipulating structural stiffness and aeroelastic twist. It creates a wing that is lighter and more flexible while maintaining the target lift. However, this comes with:

- substantially increased drag;
    

## Paper summary

**Title:** _Aerostructural Topology Optimization Using High Fidelity Modeling_  
**Authors:** Pedro Gomes and Rafael Palacios  
**Journal:** _Structural and Multidisciplinary Optimization_, Volume 65, Article 137, 2022  
**DOI:** 10.1007/s00158-022-03234-9

## Overview

This paper investigates density-based topology optimization of a very flexible wing using a high-fidelity fluid–structure interaction model.

The framework couples:

- Reynolds-averaged Navier–Stokes CFD;
    
- a geometrically nonlinear finite-element structural model;
    
- fluid-mesh deformation;
    
- strong partitioned fluid–structure coupling;
    
- coupled discrete-adjoint sensitivities;
    
- gradient-based topology optimization.
    

The complete implementation is developed within the open-source SU2 framework.

Unlike conventional solid–void topology optimization, the example divides the wing into two solid materials:

- a soft material;
    
- a stiff material.
    

The complete wing remains filled with material. The optimizer decides where the stiff material should be placed to recover a required lift coefficient while limiting compliance and reducing the stiff-material fraction.

The central finding is that the optimizer can exploit strong aeroelastic coupling to recover lift using a lighter and more flexible internal structure. However, conventional compliance and material-fraction formulations do not naturally produce a discrete two-material topology because the structure is responsible both for carrying the aerodynamic load and creating it.

The final design recovers the target lift with only approximately **33.8% stiff material**, but its drag is almost **40% higher** than the aerodynamically optimized baseline. This exposes a fundamental limitation of optimizing topology without simultaneously changing aerodynamic shape or angle of attack.

# Literature context

The paper distinguishes between conventional structural topology optimization and fully coupled aerostructural topology optimization.

## Industrial topology optimization

Industrial aircraft applications have largely used a decoupled approach:

- a structural component is isolated;
    
- aerodynamic loads are prescribed and held fixed;
    
- topology optimization generates a structural concept;
    
- subsequent sizing and detailed design refine the result.
    

Examples include ribs, brackets, and other local airframe components.

This approach is computationally practical, but it cannot exploit the feedback between structural deformation and aerodynamic loading.

## Earlier coupled topology optimization

Previous research introduced aeroelastic effects into topology optimization for:

- complete wingboxes;
    
- ribs and spars;
    
- morphing wings;
    
- load alleviation;
    
- flutter tailoring;
    
- active and passive aeroelastic control.
    

The paper cites work by James, Dunning, Maute, Stanford, Kambampati, and others.

Most earlier studies used:

- vortex-lattice aerodynamics;
    
- panel methods;
    
- Euler CFD;
    
- geometrically linear structures;
    
- relatively small computational models.
    

These models are suitable for exploring general load-path and aeroelastic concepts, but the authors identify two important deficiencies.

### Inviscid aerodynamic models

Topology optimization can produce surface irregularities as the wing deforms. An inviscid model does not penalize the viscous drag associated with these irregularities.

Consequently, the optimizer may exploit nonphysical or aerodynamically poor surface deformation.

RANS CFD introduces a physical penalty for:

- surface waviness;
    
- unfavorable pressure gradients;
    
- boundary-layer disruption;
    
- flow separation;
    
- viscous drag.
    

### Linear structural models

A geometrically linear model can artificially increase the wing’s projected area as it bends because it does not enforce the relevant large-deformation kinematics.

For very flexible wings, a nonlinear model is needed to capture:

- large displacement;
    
- large rotation;
    
- projected-span reduction;
    
- deformation-dependent aerodynamic loading;
    
- stress stiffening;
    
- local instability.
    

The nonlinear structural model also allows some local buckling behavior to emerge implicitly, although it does not replace explicit buckling constraints.

# Research objectives

The paper explores three main questions:

1. Can high-fidelity aerostructural topology optimization use internal structural design to recover aerodynamic performance lost through increased flexibility?
    
2. What structural mechanisms emerge when topology controls the load-generating deformation of the wing?
    
3. How can the computational cost and persistent intermediate-density problem be reduced?
    

The authors treat this as a proof of concept rather than a complete aircraft-wing design.

# High-fidelity framework

## Partitioned FSI solution

The fluid and structural solvers are coupled using a partitioned block Gauss–Seidel procedure.

Each coupling cycle performs:

1. CFD analysis on the current deformed mesh;
    
2. transfer of fluid tractions to the structure;
    
3. nonlinear structural solution;
    
4. transfer of structural displacement to the fluid boundary;
    
5. deformation of the volume mesh;
    
6. repetition until coupled convergence.
    

A fixed displacement-relaxation factor between approximately 0.6 and 0.8 is used to stabilize the FSI iterations.

Relaxation becomes especially important during optimization because intermediate designs can become extremely flexible.

# Aerodynamic model

The fluid dynamics are modeled with the RANS equations using SU2’s median-dual finite-volume discretization.

The formulation uses:

- compressible Newtonian flow;
    
- ideal-gas thermodynamics;
    
- Roe convective fluxes;
    
- second-order spatial reconstruction;
    
- Green–Gauss gradients;
    
- Venkatakrishnan–Wang limiting;
    
- the “noft2” Spalart–Allmaras turbulence model.
    

The turbulence equations are solved separately from the mean-flow equations.

## Newton–Krylov flow solver

A finite-difference matrix-free Newton–Krylov method is implemented for the flow problem.

Jacobian–vector products are obtained without assembling the exact flow Jacobian. An incomplete LU factorization of the approximate Jacobian is used as the linear preconditioner.

The authors identify this preconditioner as a computational bottleneck. It limits the maximum practical CFL number to approximately 100 and makes a fully coupled flow–turbulence Newton formulation unattractive for this study.

The use of Newton–Krylov improves robustness, which is especially important in optimization because intermediate topologies may generate challenging deformed meshes and flow states.

# Structural model

The structural model uses a finite-strain formulation with a Neo-Hookean constitutive law.

The equilibrium equations are solved using:

- Newton–Raphson nonlinear iterations;
    
- tangent stiffness matrices;
    
- a sparse direct solver from PaStiX.
    

Only linear finite elements are available in the employed SU2 structural implementation, but the kinematics and constitutive response are geometrically nonlinear.

This is essential because wingtip deflections become comparable to the wing chord.

# Mesh deformation and interface transfer

The fluid volume mesh is deformed by solving a pseudo-elasticity problem.

Fluid tractions and structural displacements are exchanged through isoparametric interpolation.

The transfer scheme connects the nonmatching fluid and structural meshes while maintaining the required mapping of:

- surface forces;
    
- structural motion;
    
- aerodynamic geometry.
    

# Coupled discrete adjoint

Gradients are obtained using a coupled discrete-adjoint method generated through algorithmic differentiation.

The adjoint includes the complete chain of dependencies:

**material distribution → stiffness → structural deformation → fluid-mesh deformation → RANS solution → aerodynamic forces → structural response → objective and constraints.**

The coupled adjoint system is solved using a partitioned block Gauss–Seidel approach similar to the primal FSI system.

## Fluid adjoint

The fluid adjoint is formulated as a matrix-free linear system and solved using GMRES.

The authors find that directly applying the reverse-differentiated primal fixed-point iteration can be unstable or slow. To improve the adjoint solution, a fixed number of relaxed Richardson iterations is recorded in the primal solver and used as a linear smoother within GMRES.

Typical settings are:

- 20–30 Richardson iterations;
    
- relaxation between 0.4 and 0.7.
    

This reduces the residual by one to two orders of magnitude and produces an effective preconditioner for the Krylov adjoint.

## Structural adjoint

The structural adjoint converges much more easily because the inverse tangent stiffness matrix is already a close approximation to the inverse structural Jacobian.

Approximately five structural-adjoint iterations are generally sufficient.

# Density-based topology formulation

Each structural element receives a design density between zero and one.

Because this is a two-material problem:

- zero corresponds to the soft material;
    
- one corresponds to the stiff material;
    
- intermediate values represent an interpolated material.
    

A modified SIMP law interpolates the elastic modulus between the soft and stiff phases.

A fixed SIMP exponent of **3** is used.

## Density filter

A conical density filter suppresses checkerboarding and controls small-scale variations.

The structural elements are highly stretched in the spanwise direction. A conventional Euclidean filter radius based on the longest element dimension would cover nearly the complete wing thickness.

The authors therefore restrict the filter neighborhood to immediate neighbor relationships and set the radius to 1.5 times the largest element dimension.

This produces a practical filter but still leaves substantial intermediate-density regions.

# Why a two-material problem is used

The authors avoid a true solid–void formulation for several reasons:

- the outer aerodynamic surface always remains supported;
    
- large unsupported regions and mesh distortions are avoided;
    
- additive-manufacturing support requirements could be reduced;
    
- the optimization remains structurally connected;
    
- numerical failure from near-zero stiffness is less likely.
    

The soft material has nonzero stiffness and occupies the complete domain. The optimizer determines where stiff material is necessary.

The chosen elastic moduli are:

|Phase|Young’s modulus|
|---|--:|
|Soft material|1.5 GPa|
|Stiff material|30 GPa|

These are artificial materials selected to produce large aeroelastic deformation and expose the relevant mechanisms. The authors do not claim that this exact material pair exists or is directly manufacturable.

# Optimization algorithm

The constraints are incorporated through an exterior penalty method.

This converts the constrained problem into a sequence of bounded unconstrained problems. The penalty factors can be increased between outer iterations until the constraints meet a prescribed tolerance.

The bounded optimizer is L-BFGS-B from SciPy.

The authors report that, in their preliminary tests:

- L-BFGS-B outperformed MMA;
    
- IPOPT underperformed L-BFGS-B for the considered topology problems.
    

They also note that the exterior-penalty approach may reduce adjoint cost because the combined penalized objective can potentially be differentiated with a single adjoint solve per operating condition.

# Computational scale

The baseline problem uses:

- approximately **4.1 million fluid nodes**;
    
- approximately **220,000 structural nodes**.
    

The authors state that their broader SU2 developments had demonstrated scalability to approximately:

- 10710^7 fluid nodes;
    
- 10610^6 structural nodes.
    

This is among the paper’s major contributions: applying viscous CFD and nonlinear structural mechanics to a three-dimensional wing-level topology-optimization problem.

However, it remains far below the billion-node scale achieved in some fixed-load structural topology optimizations because the FSI problem is substantially more expensive.

# Baseline wing

The test case is a small cantilever wing.

|Parameter|Value|
|---|--:|
|Wingspan|1 m|
|Root chord|0.25 m|
|Tip chord|0.175 m|
|Root thickness|9% chord|
|Tip thickness|7.2% chord|
|Quarter-chord sweep|5°|
|Baseline twist|−3°|
|Mach number|0.6|
|Root Reynolds number|3.7 million|
|Temperature|273.15 K|
|Initial angle of attack|4°|

The initial sections are generated by interpolating between symmetric four-digit NACA airfoils.

# Baseline aerodynamic shape optimization

Before optimizing topology, the outer wing shape is optimized for minimum drag.

## Design variables

A free-form deformation volume contains seven spanwise stations and 98 visible control points.

The optimization uses **110 shape variables**, controlling:

- vertical surface movement;
    
- chord;
    
- chordwise translation;
    
- effective incidence and camber.
    

## Constraints

The shape optimization imposes:

- minimum lift coefficient of 0.29;
    
- pitching-moment coefficient no lower than −0.06;
    
- minimum thickness of 7.2% chord.
    

SLSQP is used for this aerodynamic-shape optimization.

## Initial performance

At 4° angle of attack, the initial wing has:

|Coefficient|Initial value|
|---|--:|
|Lift|0.295|
|Drag|0.0103|
|Pitching moment|−0.0429|

## Optimized baseline

The drag coefficient decreases to **0.00829**, corresponding to a reduction of almost **20%**.

All constraints become active.

The optimizer:

- shifts lift away from the tip;
    
- increases loading over the inner half-span;
    
- produces a more nearly elliptical lift distribution;
    
- increases camber toward the tip;
    
- reduces chord in the root region;
    
- modifies local incidence to satisfy the pitching-moment constraint.
    

This optimized near-rigid wing becomes the aerodynamic reference for the topology study.

# Topology-optimization strategy

A softer solid wing with uniform modulus of 22.3 GPa is first evaluated using the optimized external geometry.

Greater flexibility causes negative elastic twist, reducing the lift coefficient from the target 0.29 to approximately **0.24**.

The topology optimization must recover the missing lift using material placement alone.

The optimizer cannot change:

- the undeformed aerodynamic shape;
    
- root angle of attack;
    
- flow condition.
    

It can only rearrange stiff and soft material.

The process is divided into four steps.

# Step 1: Recovering lift

The optimization begins with a nearly uniform stiff-material fraction of **0.9**.

The only immediate goal is to recover the target lift coefficient of 0.29.

After **11 L-BFGS-B iterations**, the target lift is achieved.

## Physical mechanism

The optimizer removes stiff material near the leading edge of the inboard wing.

This increases the positive elastic incidence of the inner sections and counteracts:

- pitch-down deformation near the tip;
    
- loss of projected planform area caused by large bending;
    
- the associated loss of lift.
    

This is a form of deliberate **load augmentation** rather than load alleviation.

The optimizer reduces stiffness in a strategically important region so that deformation increases lift.

This result would not be captured properly with a geometrically linear model because projected-area loss is a large-deformation effect.

# Step 2: Reducing the stiff-material fraction

The second stage minimizes the fraction of stiff material while enforcing:

- lift coefficient at least 0.29;
    
- compliance no greater than 75 J.
    

After **55 iterations**, the stiff-material fraction decreases to approximately **0.33**, and the compliance constraint becomes active.

The optimizer removes stiff material from low-strain areas, particularly near the wingtip.

However, the material distribution remains highly non-discrete.

The authors identify two causes:

- the stage contains relatively few iterations for a topology problem;
    
- the lift requirement encourages removing stiff material from the highly strained root region to create favorable twist.
    

The second mechanism directly conflicts with structural efficiency.

# Step 3: Lift-constrained compliance minimization

The third stage reverses the roles of compliance and material fraction.

It minimizes compliance while enforcing:

- lift coefficient near 0.29;
    
- stiff-material fraction no greater than 0.4.
    

After **225 iterations**, the solution has:

- lift coefficient: **0.286**;
    
- compliance: **38.1 J**;
    
- stiff-material fraction: **0.403**.
    

The topology becomes more distinct, but only approximately **50% of the design variables** lie at their lower or upper bounds.

Thus, even with SIMP penalization, the aerostructural problem does not naturally converge toward a clean two-material layout.

# Alternative mass-minimization formulation

The authors also minimize stiff-material fraction under:

- lift constraint;
    
- tighter compliance limit of 40 J.
    

After **180 iterations**, the solution has:

- lift coefficient: **0.285**;
    
- compliance: **40.2 J**;
    
- stiff fraction: **0.336**.
    

The result remains non-discrete.

The paper explains that distributed aerodynamic pressure is efficiently supported by many distributed semi-stiff regions. Concentrating stiffness into a few completely stiff members is not necessarily advantageous for the stated objective.

This differs from many purely structural topology problems, where compliance and SIMP penalization naturally encourage a black-and-white design.

# Step 4: Improving discreteness

To address both high computational cost and intermediate density, the authors introduce a two-part post-processing strategy.

## Fixed-load structural refinement

The fluid loads from the last fully coupled analysis are frozen.

The optimizer then minimizes:

- a non-discreteness metric;
    
- error relative to a target surface-deformation field.
    

Only the structural problem is solved during this stage, making each iteration much cheaper than a complete RANS-FSI iteration.

The target deformation prevents the topology from moving too far from the aerodynamic state used to generate the fixed loads.

After **1,000 inexpensive structural iterations**:

- non-discreteness decreases from 0.30 to 0.20;
    
- surface-deformation error reaches approximately 4×10−84\times10^{-8};
    
- stiff fraction remains approximately 0.339;
    
- 75% of the variables lie within 2% of their bounds.
    

When calculated using the unfiltered variables, the non-discreteness is approximately 0.008, indicating that much of the residual gray region is introduced by filtering.

## Restoring coupled aerodynamic feasibility

The fixed-load discreteness refinement reduces the lift coefficient to approximately 0.272.

A final fully coupled FSI optimization is therefore performed to restore:

- lift coefficient of 0.29;
    
- maximum stiff fraction of 0.35.
    

After **25 iterations**, lift is recovered while the improved discreteness and stiff fraction are retained.

The final compliance rises to **42.3 J**.

# Evolution of the final design

|Stage|Drag coefficient|Lift coefficient|Compliance|Stiff fraction|
|---|--:|--:|--:|--:|
|Recover lift|0.00917|0.290|44.8 J|0.938|
|Minimize compliance|0.0109|0.286|38.1 J|0.403|
|Minimize stiff fraction|0.0113|0.285|40.2 J|0.336|
|Final design|0.0115|0.290|42.3 J|0.338|

The final design uses only approximately one-third stiff material and recovers the target lift, but the aerodynamic penalty is substantial.

# Aerodynamic performance of the topology

The aerodynamically optimized baseline has a drag coefficient of **0.00829**.

The final topology has a drag coefficient of **0.0115**, nearly **40% higher**.

Several mechanisms cause the increase.

## Projected-area loss

Large bending reduces projected span and area. The wing therefore operates at a higher effective wing loading.

## Distorted spanwise lift distribution

The baseline outer shape was optimized for a near-rigid wing. Once the internal material is softened, the deformed shape no longer produces the intended elliptical loading.

## Inboard load augmentation

The topology recovers lift by increasing incidence and loading over the inboard wing.

## Outboard unloading

Beyond approximately 60% span, very little stiff material remains. The outboard wing twists leading-edge down and loses lift.

The inboard wing must compensate, moving the lift distribution away from the aerodynamic optimum.

# Structural mechanisms in the final topology

The topology places small regions of stiff material near the leading and trailing edges of the outer wing.

These patches maximize torsional stiffness and prevent even greater negative incidence near the tip.

However, they are not fully connected to the main root-connected stiff structure. The soft material between them undergoes high compression and shear.

When the authors plot von Mises stress normalized by local modulus, these disconnected stiff regions create clear structural concerns.

The result demonstrates that a design can satisfy:

- global lift;
    
- global compliance;
    
- material-fraction limits;
    

while still having undesirable local stress concentrations and poorly connected primary load paths.

This motivates the addition of explicit stress constraints.

# Why discrete topology is difficult

The paper identifies several reasons that aerodynamically driven topology optimization does not behave like a conventional compliance problem.

## The structure generates and carries the load

Changing stiffness changes aerodynamic deformation, which changes the load itself.

A region that appears structurally inefficient may be essential for generating the desired lift distribution.

## Aerodynamic objectives do not prefer maximum stiffness

A perfectly stiff structure is not necessarily aerodynamically optimal. Local flexibility may be needed to produce beneficial twist.

## Distributed pressure favors distributed supports

Smooth aerodynamic surfaces may be supported more efficiently by many small or intermediate-stiffness features than by a few completely stiff members.

## Filtering creates gray transition regions

Even if the raw design variables become nearly binary, filtered physical densities retain intermediate values at material interfaces.

## Compliance and aerodynamic constraints conflict

Reducing compliance favors retaining stiffness in highly strained root regions. Recovering lift may require removing stiffness from those same regions to produce load-augmenting twist.

# Optimization workflow proposed by the authors

The paper recommends the following practical sequence:

1. **Establish aerodynamic feasibility**  
    Determine whether topology alone can meet the aerodynamic target. This typically requires around ten coupled iterations.
    
2. **Approximately solve the main topology problem**  
    Determine useful structural targets such as compliance and stiff fraction. This requires approximately one hundred or more coupled iterations.
    
3. **Improve discreteness inexpensively**  
    Freeze the aerodynamic loads and optimize only the structure while targeting the previous surface deformation.
    
4. **Restore aerodynamic feasibility**  
    Return to the coupled FSI model and correct any loss of lift or other aerodynamic constraints.
    

The expensive work is concentrated in the second step. The third and fourth stages act as controlled post-processing.

# Limitations

## Single operating point

Only one Mach number and aerodynamic state are optimized.

The authors note that the true advantages of compliant-wing design are more likely to emerge in multipoint optimization, where one topology must perform across several conditions.

## No simultaneous shape and topology optimization

The aerodynamic shape is optimized first and then frozen.

The topology is therefore forced to recover aerodynamic performance using stiffness redistribution alone.

A simultaneous optimization of shape, angle of attack, and topology could avoid much of the drag penalty.

## No angle-of-attack variable during topology optimization

Allowing angle of attack to increase could recover lift without severely weakening the root structure.

However, that would remove the deliberate load-augmentation mechanism the authors wished to study.

## No stress constraint

Compliance does not prevent local stress concentrations or disconnected stiff regions.

The final topology has soft material carrying high strain between isolated stiff patches.

## No explicit buckling constraint

The nonlinear structural model can capture some instability behavior, but the formulation does not impose a controlled buckling safety margin.

## Artificial material system

The soft and stiff moduli are selected to produce a useful numerical demonstration. Their practical manufacturability is not established.

## Filter and mesh dependence

The structural elements are elongated, and the modified neighborhood definition makes the filtering problem-specific.

The resulting feature sizes and intermediate regions may change with mesh resolution and filtering strategy.

## Limited topology resolution

The structural solver cannot yet scale to the billion-element resolution achieved in fixed-load structural optimization.

Small features required to support distributed pressure smoothly may therefore be unresolved.

## Sequential optimization path

The four-stage procedure is not guaranteed to converge to the same solution as a unified constrained optimization.

Each step begins from the previous local solution, so the result is path dependent.

## High computational cost

The aerostructural topology problem requires approximately ten times more coupled iterations than aerodynamic shape optimization.

Every coupled iteration involves:

- RANS CFD;
    
- nonlinear structural analysis;
    
- mesh deformation;
    
- interface transfer;
    
- coupled primal convergence;
    
- coupled adjoint convergence.
    

# Main conclusions

The paper demonstrates that high-fidelity three-dimensional aerostructural topology optimization is computationally feasible with:

- RANS aerodynamics;
    
- geometric structural nonlinearity;
    
- strongly coupled FSI;
    
- discrete-adjoint gradients;
    
- hundreds of thousands of structural degrees of freedom;
    
- millions of fluid unknowns.
    

The optimizer successfully uses internal topology to recover lift lost through increased flexibility. It does this by reducing inboard leading-edge stiffness, producing positive elastic incidence and increased inboard loading.

The stiff-material fraction is reduced from almost completely stiff to approximately **33.8%**, while restoring the target lift coefficient of **0.29**.

However, this comes with important penalties:

- drag rises from 0.00829 to 0.0115;
    
- compliance increases relative to its best intermediate value;
    
- stiff load paths become partially disconnected;
    
- local stress concerns emerge;
    
- the topology does not naturally become fully discrete.
    

The paper’s central physical message is:

> In aerostructural topology optimization, material distribution controls not only how the load is carried but also how the load is generated.

This makes aerostructural topology optimization fundamentally different from fixed-load compliance minimization.

The central methodological message is:

> High-fidelity models are necessary to prevent the optimizer from exploiting inviscid aerodynamics or linear structural kinematics, but their expense requires carefully staged optimization and reduced-cost topology refinement.

The authors conclude that the most promising future direction is simultaneous aerodynamic-shape and structural-topology optimization across multiple operating conditions, with additional stress, manufacturability, and performance constraints.

The paper is available here: [s00158-022-03234-9.pdf](sandbox:/workspace/scratch/ab005ac218af/upload/s00158-022-03234-9.pdf).