## Paper summary

**Title:** _Concurrent Aerostructural Topology Optimization of a Wing Box_  
**Authors:** Kai A. James, Graeme J. Kennedy, and Joaquim R. R. A. Martins  
**Journal:** _Computers & Structures_, Volume 134, 2014, pp. 1–17  
**DOI:** 10.1016/j.compstruc.2013.12.007

## Overview

This paper presents a multidisciplinary framework that optimizes the aerodynamic shape and internal structural topology of a flexible aircraft wing **concurrently**.

The aerodynamic design is controlled through the wing’s spanwise jig-twist distribution, while the structural design is represented by a three-dimensional SIMP density field inside the wingbox. Because structural deformation changes the aerodynamic shape and aerodynamic loading controls the structural response, the two sets of variables are optimized in a fully coupled aerostructural system.

The authors compare three design procedures:

1. **Sequential A:** optimize twist for aerodynamic efficiency, then optimize structural topology.
    
2. **Sequential B:** optimize twist while enforcing a structural-compliance constraint, then optimize topology.
    
3. **Concurrent MDO:** optimize twist and topology simultaneously.
    

The concurrent design achieves:

- **42% less drag than Sequential A**, the conventional sequential formulation;
    
- approximately **18% less drag than Sequential B**, the improved sequential formulation;
    
- the lowest wingbox weight of all three designs;
    
- different aeroelastic load distributions at cruise and maneuver conditions, despite using the same fixed jig shape.
    

The central finding is that the benefit of concurrent optimization comes from two mechanisms:

- it finds a better trade-off between structural mass and aerodynamic efficiency;
    
- it exploits structural flexibility to tailor the flight shape differently at cruise and maneuver conditions.
    

# Motivation and literature context

Aircraft-wing design is inherently multidisciplinary. Aerodynamic pressure deforms the wing, and the deformation changes the effective aerodynamic shape and pressure distribution. Therefore, aerodynamic geometry and internal structure cannot be designed independently without potentially losing performance.

## Industrial use of topology optimization

The paper begins by reviewing industrial applications of topology optimization.

### Airbus A380

Airbus used topology optimization for:

- inboard fixed leading-edge ribs;
    
- fuselage-door intercostals.
    

For the wingbox ribs, compliance was minimized under prescribed aerodynamic loads. The topology was subsequently refined through sizing and shape optimization. The reported aircraft-level mass saving was approximately **1,000 kg per aircraft**.

### Bombardier

Bombardier used multiple critical aerodynamic load cases to optimize two-dimensional wingbox-rib topologies. The resulting structural layouts were subsequently refined using more conventional design methods.

### Boeing 787

Boeing combined topology optimization with sizing and shape optimization for the leading-edge wingbox ribs of the Boeing 787. The resulting leading-edge structure was reported to be approximately **24–45% lighter** than that of the Boeing 777.

These examples demonstrate the industrial usefulness of topology optimization, but they generally rely on aerodynamic loads prescribed before the structural optimization begins.

## Limitations of earlier aerostructural topology optimization

Earlier academic studies introduced aeroelastic coupling into topology optimization.

Maute and Allen optimized the stiffener layout of a wing idealized as a flat plate. Aerodynamic loading depended on structural deformation, and the design minimized mass subject to lift, drag, and tip-displacement constraints.

Maute and Reich optimized the material distribution and actuator placement in a morphing airfoil.

Stanford and Ifju optimized a two-material membrane–skeleton structure for a micro-air-vehicle wing using vortex-lattice aerodynamics.

These studies demonstrated the value of coupled analysis, but the paper identifies two major limitations:

- the structural design regions were primarily two-dimensional;
    
- the aerodynamic jig shape was fixed during topology optimization.
    

Consequently, the optimizer could not modify the aerodynamic geometry and internal load path together.

## Need for three-dimensional concurrent optimization

Previous topology studies often assumed the locations of components such as ribs or spars in advance and then optimized material distribution inside those predetermined components.

The present study instead allows material to be distributed throughout the complete three-dimensional wingbox. The optimizer is not told:

- how many ribs to create;
    
- where the ribs should be placed;
    
- how many spars are required;
    
- what path a spar should follow.
    

This allows unconventional structural layouts to emerge.

The paper’s primary research question is:

> Does optimizing aerodynamic twist and structural topology simultaneously produce a better flexible wing than optimizing them sequentially?

# Concurrent multidisciplinary architecture

The framework uses the **multidisciplinary feasible architecture**. At every optimization iteration, the coupled aerodynamic and structural equations are solved to convergence before the objective, constraints, and gradients are returned to the optimizer.

This means the optimizer sees a converged aeroelastic state rather than participating directly in the solution of the discipline coupling.

The architecture includes:

- aerodynamic analysis;
    
- structural finite-element analysis;
    
- conservative force and displacement transfer;
    
- coupled Newton–Krylov solution;
    
- coupled adjoint sensitivity analysis;
    
- SIMP topology parameterization;
    
- aerodynamic twist parameterization;
    
- SNOPT optimization.
    

# Wing geometry and design variables

The outer mold line is based on the NASA Common Research Model wing.

The baseline wing has:

- a semispan of approximately **29.38 m**;
    
- a swept transonic planform;
    
- a supercritical airfoil distribution;
    
- substantial bend–twist coupling under aerodynamic load.
    

The wing is particularly suitable for this study because upward bending produces significant torsional deformation, changing the spanwise angle of attack and lift distribution.

## Aerodynamic variables

The aerodynamic shape is parameterized using eight jig-twist variables distributed along the span.

The planform and airfoil-section shapes remain fixed. Only spanwise twist changes.

The optimizer also controls an overall aircraft angle of attack for each flight condition so the required lift can be satisfied.

During shape changes, free-form deformation is used to warp the structural mesh consistently with the modified wing surface.

## Structural variables

The internal structure is parameterized using node-based SIMP variables.

Each structural node receives a pseudo-density variable. The element shape functions interpolate these variables to form a continuous material-density field.

The design interpretation is:

- density near zero: void;
    
- density near one: solid;
    
- intermediate density: partially stiff artificial material used during optimization.
    

The design space can contain tens of thousands to hundreds of thousands of structural density variables. The paper reports a derivative-verification case containing:

- 19,159 density variables;
    
- eight twist variables;
    
- one angle-of-attack variable;
    
- one penalization variable;
    
- **19,169 variables in total**.
    

The scalability investigation considers as many as approximately **715,000 design variables**.

# SIMP formulation and density filtering

The effective stiffness is controlled through the SIMP penalization method. Intermediate densities are assigned an unfavorable stiffness-to-weight ratio, encouraging the optimizer to produce nearly solid or nearly void regions.

A node-based density representation is chosen because it:

- avoids conventional elementwise checkerboarding;
    
- gives slightly higher spatial resolution;
    
- preserves the same finite-element analysis cost.
    

A spatial density filter is applied to reduce mesh dependence. Each physical density is computed as a weighted average of nearby design variables within a prescribed filter radius.

The paper acknowledges that filtering creates diffuse material boundaries. In a complete design process, the topology would be interpreted and converted into a discrete manufacturable structural layout before detailed sizing.

# Optimizer-based continuation method

A notable methodological contribution is the continuation strategy for the SIMP penalty.

## Problem with conventional continuation

A conventional approach increases the SIMP penalty manually in discrete steps. This can cause:

- discontinuities in the objective and constraints;
    
- abrupt infeasibility;
    
- invalidation of quasi-Newton Hessian approximations;
    
- premature optimizer termination;
    
- slow convergence.
    

It is particularly problematic for aeroelastic topology optimization. If the optimization begins with a strongly penalized uniform intermediate density, the effective stiffness can be extremely low, producing unrealistic deformation and failure of the coupled analysis.

## Proposed approach

The authors treat the penalization factor as an optimization variable and impose a smooth equality constraint that drives it toward a target value.

The parameters used are:

- initial penalization: **0.2**;
    
- target penalization: **3.0**;
    
- continuation exponent: **8**.
    

This produces a continuous increase in penalization while allowing the optimizer to maintain feasibility.

The convergence history shows that the penalty rises smoothly while the maneuver-compliance constraint remains near its active bound.

# Aerodynamic model

Aerodynamic loads are computed using TriPan, an unstructured three-dimensional panel method.

TriPan models inviscid lifting flow and calculates:

- surface pressures;
    
- lift;
    
- induced drag;
    
- aerodynamic forces and moments.
    

The panel method is computationally inexpensive relative to CFD, making the large-scale coupled topology-optimization problem tractable.

However, it cannot represent:

- viscous drag;
    
- wave drag;
    
- boundary-layer behavior;
    
- shock waves;
    
- flow separation;
    
- stall.
    

The authors consider this acceptable for the study because its focus is induced drag, spanwise loading, structural mass, and aeroelastic deformation.

# Structural model

The structural wingbox is discretized using eight-node linear hexahedral finite elements.

The structural equilibrium includes aerodynamic forces that depend on:

- the aerodynamic state;
    
- structural deformation;
    
- the deformed aerodynamic geometry.
    

TACS is used for:

- stiffness-matrix assembly;
    
- structural analysis;
    
- parallel linear algebra.
    

The topology optimization operates over the complete three-dimensional wingbox volume.

## Minimum wing-skin density

The aerodynamic pressure loads act on the wing surface. Allowing the optimizer to remove all surface material would create a nonphysical load-transfer problem and potentially cause excessive local deformation.

To prevent this, the top and bottom wingbox surfaces are assigned a minimum density of **0.15**, compared with a minimum of 10−310^{-3} in the interior.

The surface elements also receive reduced penalization. At the target penalty, their minimum effective penalized density is approximately 0.058.

This treatment is intended to represent a minimum wing-skin thickness while avoiding extremely thin solid elements with poor numerical behavior.

# Load and displacement transfer

The aerodynamic and structural meshes are nonmatching.

Structural displacements are extrapolated to the aerodynamic surface using rigid links connecting aerodynamic points to their nearest locations on the structural surface.

Aerodynamic forces are transferred back to the structure using the principle of virtual work.

This makes the transfer:

- consistent;
    
- conservative;
    
- capable of transferring forces and moments between nonmatching meshes.
    

The approach is an early version of the rigid-link transfer strategy used in several subsequent high-fidelity aerostructural frameworks.

# Coupled Newton–Krylov solution

The aerodynamic and structural residuals are assembled into one nonlinear coupled system.

The system is solved using an approximate Newton method. Each Newton correction is computed using flexible GMRES.

A block preconditioner combines separate aerodynamic and structural preconditioners:

- aerodynamic block-Jacobi with local incomplete LU;
    
- structural approximate-Schur preconditioning;
    
- an inner GMRES solve for the approximate global Schur-complement system.
    

Flexible GMRES is required because the nested structural preconditioner is nonstationary.

This approach allows the aerodynamic and structural state variables to be solved simultaneously rather than through simple fixed-point iteration.

# Coupled adjoint sensitivity analysis

A coupled adjoint method computes gradients of drag, lift, compliance, and other functions with respect to all design variables.

This is essential because the problem contains thousands to hundreds of thousands of density variables. Finite differences would require one or more complete coupled aerostructural solutions per design variable.

In contrast, one adjoint solution gives the derivative of one function with respect to every design variable.

The adjoint system is solved using preconditioned flexible GMRES, employing the same general preconditioning strategy as the primal Newton corrections.

Derivative verification against central finite differences shows close agreement for:

- drag;
    
- lift;
    
- structural compliance.
    

Both primal and adjoint systems are converged to a residual tolerance of 10−710^{-7}.

# Parallel performance

The coupled solver is implemented for distributed-memory parallel computing using MPI.

The authors study performance with:

- 3;
    
- 6;
    
- 12;
    
- 24;
    
- 48;
    
- 120 processors.
    

Approximately two-thirds of the processors are assigned to the structural model and one-third to the aerodynamic model.

Strong parallel speedup is observed up to approximately **48 processors**. At 120 processors, communication overhead outweighs the benefit of additional parallelism for the tested problem.

The structural solve is the dominant computational and memory cost.

For a case with approximately 715,000 design variables:

- stiffness-factorization storage requires approximately **67 GB**;
    
- the estimated practical upper limit with the available 96 GB structural allocation is approximately **800,000–900,000 variables**.
    

The authors estimate that one million variables would exceed the available memory after accounting for auxiliary arrays and operating-system requirements.

# Aerodynamic-tailoring test

Before solving the complete aerostructural topology problem, the authors validate the framework through twist optimization.

The internal structural density is held uniform at 0.35, and the twist variables are optimized at:

- cruise Mach number: **0.74**;
    
- prescribed half-aircraft lift: **1964 kN**.
    

The goal is to recover the elliptical spanwise lift distribution that minimizes induced drag.

## Effect of aeroelastic deformation

The baseline swept wing bends upward under lift. Bend–twist coupling causes leading-edge-down torsion toward the tip, reducing the local angle of attack and shifting lift inboard.

The optimizer compensates by increasing the jig twist in the outer wing. Thus, the unloaded jig shape is not aerodynamically optimal by itself; it becomes optimal only after structural deformation under the prescribed cruise load.

This illustrates why aerodynamic shape optimization must account for wing flexibility.

## Drag results

|Configuration|Rigid aerodynamic analysis|Flexible aeroelastic analysis|
|---|--:|--:|
|Baseline wing|0.014868|0.015642|
|Twist-optimized wing|0.014412|0.014303|

Under the coupled aeroelastic analysis, twist optimization reduces the drag coefficient by approximately **8.5%** relative to the flexible baseline.

A rigid analysis would incorrectly predict both the baseline and optimized performance because it neglects deformation-induced twist.

# Aerostructural optimization problem

## Objective

The objective is to minimize lift-induced drag at cruise.

Although drag is the explicit objective, structural weight affects it indirectly. A lighter wing reduces total aircraft weight, which reduces the lift required in cruise and therefore reduces induced drag.

The optimization thus contains an implicit aerodynamic–structural trade-off.

## Flight conditions

Two aeroelastic conditions are solved simultaneously:

- **Cruise:** lift equals aircraft weight.
    
- **Maneuver:** lift equals twice aircraft weight.
    

The compliance constraint is applied only at the **2g maneuver condition**.

Each flight condition has its own angle-of-attack variable.

## Aircraft weight model

Aircraft weight is the sum of:

- optimized wingbox weight;
    
- a fixed contribution representing the fuselage and all other aircraft components.
    

The fixed half-aircraft weight is set to approximately 7×1057\times10^5 N, based approximately on a Boeing 777-300-sized aircraft.

## Structural constraint

Maneuver compliance is constrained to a maximum of approximately **20 kJ**.

For the unpenalized baseline structure, this corresponds to a vertical tip displacement of approximately:

- 2 m;
    
- 6.7% of the wing semispan.
    

Compliance is used as a surrogate for detailed stress and failure constraints. The authors explain that stress-constrained topology optimization introduces stress-singularity difficulties. The topology result is therefore intended as a conceptual load-path design that would later undergo detailed sizing and shape optimization.

# Sequential and concurrent design procedures

## Sequential A

The first stage minimizes drag by varying only jig twist. Structural compliance is ignored.

The resulting optimized twist is frozen. Structural topology is then optimized under the maneuver compliance constraint.

This resembles the standard practice of optimizing aerodynamics first and subsequently designing the structure for the resulting loads.

## Sequential B

The aerodynamic twist optimization also includes the maneuver-compliance constraint.

This encourages a more root-loaded aerodynamic distribution before topology optimization begins.

The optimized twist is then frozen and the topology is optimized.

Sequential B is a stronger comparison because it allows structural considerations to influence the aerodynamic design, even though the design stages remain separate.

## Concurrent MDO

The concurrent formulation simultaneously optimizes:

- jig twist;
    
- structural density distribution;
    
- cruise angle of attack;
    
- maneuver angle of attack;
    
- SIMP penalization.
    

The optimizer can therefore coordinate the structural stiffness distribution, structural mass, flight deformation, and aerodynamic loading.

# Principal results

|Method|Drag coefficient|Wingbox weight|Lift coefficient|Oswald efficiency|Wall time|
|---|--:|--:|--:|--:|--:|
|Sequential A|0.00588|572 kN|0.404|0.984|9 h 33 min|
|Sequential B|0.00414|312 kN|0.322|0.884|10 h 24 min|
|Concurrent MDO|0.00340|253 kN|0.303|0.955|13 h 12 min|

All three optimizations are run on 96 processors, with 48 assigned to each flight condition.

## Improvement over Sequential A

The concurrent MDO wing produces approximately **42% less drag** than Sequential A.

Sequential A has the highest Oswald efficiency because its twist was optimized almost exclusively to generate an elliptical lift distribution. However, its outboard loading produces high bending moments, requiring a much heavier wingbox.

Its wingbox weight is approximately:

- 126% greater than the MDO wingbox;
    
- 83% greater than the Sequential B wingbox.
    

The heavier aircraft requires more cruise lift, which increases induced drag despite the excellent span efficiency.

## Improvement over Sequential B

Sequential B sacrifices span efficiency to shift lift inboard and reduce structural loads. This decreases wingbox weight considerably relative to Sequential A.

Nevertheless, the concurrent MDO wing produces approximately **18% less drag** than Sequential B and is approximately **19% lighter in wingbox weight**.

This shows that merely including a compliance constraint in the aerodynamic stage improves sequential design, but it does not fully reproduce the simultaneous optimum.

# Aerodynamic–structural trade-off

The comparison demonstrates that an elliptical lift distribution is not necessarily optimal at the complete aircraft level.

For a fixed total weight and span, elliptical loading minimizes induced drag. However, elliptical loading may also place relatively high lift near the wingtip, increasing:

- wing-root bending moment;
    
- structural compliance;
    
- required structural material;
    
- aircraft weight;
    
- required lift;
    
- induced drag.
    

The MDO optimizer accepts a modest reduction in span efficiency to obtain a much lighter wing.

The results illustrate the distinction between:

- an **aerodynamic optimum**, which favors an elliptical loading;
    
- an **aerostructural optimum**, which balances loading, structural mass, and induced drag.
    

# Aeroelastic tailoring between flight conditions

A further benefit of concurrent MDO is that it uses deformation to generate different lift distributions at cruise and maneuver conditions.

The same jig shape must serve both operating conditions. Sequential optimization produces nearly the same normalized lift distribution at cruise and during the maneuver.

The MDO design behaves differently:

- during the 2g maneuver, loading shifts inboard, reducing bending moment and compliance;
    
- during cruise, the loading becomes closer to elliptical, increasing aerodynamic efficiency.
    

This is achieved through the optimized interaction between:

- jig twist;
    
- structural topology;
    
- stiffness distribution;
    
- load-dependent deformation.
    

The result is a form of passive aeroelastic tailoring. The wing automatically adopts a structurally favorable flight shape at high load and an aerodynamically favorable flight shape at cruise.

# Optimized structural topologies

All three optimized structures are dominated by a primary spar-like load path extending from the wing root toward the tip.

The spar:

- begins in the aft portion of the wingbox near the root;
    
- moves toward the leading edge farther outboard;
    
- has less effective sweep than the wing itself.
    

This reduced spar sweep decreases bend–twist coupling and lowers compliance.

The optimized structures depart substantially from conventional rib-and-spar layouts.

In the MDO and Sequential B solutions:

- much of the wingbox interior is void;
    
- low-density surface material transfers distributed pressure loads;
    
- one dominant spar-like member carries the primary loads to the root;
    
- conventional rib-like members do not clearly emerge.
    

The low-density surface material acts as a secondary load-transfer structure connecting the aerodynamic surface to the primary spar.

# Intermediate densities and non-uniqueness

The optimized designs retain regions of low but nonzero density, particularly near loaded surfaces.

These regions are important because they transmit pressure loads to the primary structure, but they do not correspond directly to a manufacturable material layout.

The authors attribute this partly to non-uniqueness in topology optimization under distributed loading. Many fine load-transfer patterns can provide nearly identical compliance, and the density formulation represents these using diffuse intermediate material.

Increasing mesh resolution alone will not necessarily eliminate this behavior. A designer must eventually interpret the density field and construct a discrete manufacturable layout.

# Computational cost

The concurrent MDO procedure is slower than the sequential approaches:

- Sequential A: 9 h 33 min;
    
- Sequential B: 10 h 24 min;
    
- MDO: 13 h 12 min.
    

The additional time is caused by:

- a larger simultaneous design space;
    
- derivatives with respect to both aerodynamic and structural variables;
    
- greater optimizer complexity.
    

Nevertheless, the runtime increase is relatively modest compared with the performance improvement obtained.

# Limitations

## Low aerodynamic fidelity

The panel method predicts induced drag but cannot represent:

- viscous drag;
    
- transonic wave drag;
    
- shock-induced separation;
    
- stall;
    
- boundary-layer effects.
    

Although the CRM wing is a transonic geometry, this study does not perform a high-fidelity transonic CFD optimization.

## Linear structural analysis

The structure is modeled with linear finite elements. Large-deformation geometric nonlinearity is not considered.

## Compliance instead of stress constraints

The optimization constrains global compliance rather than:

- local material stress;
    
- strain;
    
- fatigue;
    
- damage;
    
- local strength.
    

A compliant structure is not automatically safe at every local point.

## No buckling constraints

The optimized designs contain few conventional ribs and large unsupported regions. They would probably be vulnerable to:

- skin buckling;
    
- spar buckling;
    
- local panel instability.
    

The authors explicitly state that buckling constraints could produce more robust and practical layouts.

## Limited manufacturability

The formulation does not enforce:

- minimum member size beyond density filtering;
    
- standard rib-and-spar construction;
    
- access and inspection requirements;
    
- fuel-system packaging;
    
- control-system installation;
    
- discrete skin thicknesses;
    
- joining constraints;
    
- additive-manufacturing limitations.
    

## Only twist is optimized aerodynamically

Planform, airfoil shape, sweep, chord, and thickness remain fixed. Therefore, “optimal” refers only to the variables and constraints included in the stated problem.

## Only two flight conditions

The formulation includes:

- one cruise condition;
    
- one 2g maneuver condition.
    

A practical wing would require many additional conditions, including:

- positive and negative maneuver loads;
    
- gusts;
    
- takeoff and landing;
    
- off-design cruise;
    
- flutter;
    
- control-surface effectiveness;
    
- fuel and payload variations.
    

## Control authority is not constrained

The optimized maneuver load distributions may not be achievable while retaining practical control-surface function. The authors suggest imposing local lift constraints to reflect aileron and control-authority requirements.

# Intended role in the design process

The authors do not present the topology as a production-ready wingbox.

Instead, the framework is intended for early conceptual design:

1. generate a three-dimensional load-path concept;
    
2. interpret the density field as a discrete structural layout;
    
3. introduce realistic ribs, spars, skins, joints, and systems;
    
4. perform sizing and shape optimization;
    
5. enforce stress, buckling, fatigue, manufacturing, and certification constraints.
    

The topology optimization determines the broad structural architecture and its interaction with aerodynamic shape. Detailed structural design would follow.

# Main conclusions

The study demonstrates that optimizing aerodynamic shape and structural topology separately can miss valuable multidisciplinary interactions.

The concurrent design achieves:

- **42% lower drag than the standard sequential design**;
    
- **18% lower drag than the improved sequential design**;
    
- the lowest wingbox mass;
    
- a better compromise between span efficiency and structural loading;
    
- passive aeroelastic tailoring across cruise and maneuver conditions.
    

The conventional sequential design produces an excellent aerodynamic lift distribution but a heavy structure. The improved sequential design introduces structural awareness during twist optimization, but the frozen jig shape still prevents complete coordination of geometry, topology, and deformation.

The concurrent framework succeeds because it can simultaneously determine:

- where lift should be produced;
    
- how the structure should carry that lift;
    
- how much structural mass is required;
    
- how deformation should alter the flight shape under different loads.
    

The most important physical insight is:

> The aerodynamically optimal lift distribution is not necessarily the aircraft-level optimum once structural weight and aeroelastic deformation are included.

A slightly less efficient spanwise loading can produce a much lighter structure, lowering the lift requirement and ultimately reducing induced drag.

The second major insight is that flexibility can be deliberately exploited. The MDO wing uses the same jig geometry but deforms into:

- a more nearly elliptical, aerodynamically efficient shape at cruise;
    
- a more root-loaded, structurally favorable shape during maneuver.
    

The paper therefore establishes an early computational foundation for concurrent aeroelastic topology optimization—the same broad design philosophy now being extended to higher-fidelity CFD, more realistic structural models, topology optimization, and coupled-adjoint methods.

The paper is available here: [1-s2.0-S0045794913003398-main.pdf](sandbox:/workspace/scratch/ab005ac218af/upload/1-s2.0-S0045794913003398-main.pdf).