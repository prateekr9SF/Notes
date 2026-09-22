## Paper summary

**Title:** _Multipoint High-Fidelity Aerostructural Optimization of a Transport Aircraft Configuration_  
**Authors:** Gaetan K. W. Kenway and Joaquim R. R. A. Martins  
**Journal:** _Journal of Aircraft_, Vol. 51, No. 1, 2014  
**DOI:** 10.2514/1.C032150

### Overview

This paper demonstrates large-scale, high-fidelity **aerostructural optimization of a transonic transport aircraft wing**. The central idea is that aerodynamic shape and structural sizing should be optimized **simultaneously**, rather than first optimizing the aerodynamic shape and subsequently sizing the structure.

The authors use the **NASA Common Research Model (CRM)** as the baseline aircraft and construct a detailed wing-box finite-element model representative of a modern transport aircraft. Two optimization problems are considered: minimizing **takeoff gross weight (TOGW)** and minimizing **cruise fuel burn**.

A particularly important contribution is the scale of the problem. The optimization combines a roughly **2-million-cell CFD model**, a **300,000-DOF structural model**, hundreds of design variables, multiple operating conditions, and coupled adjoint sensitivities.

### Motivation and literature context

The authors motivate aerostructural optimization by emphasizing that aerodynamics and structures are tightly coupled in flexible wings. Aerodynamic loads deform the wing, and those deformations change the aerodynamic shape and therefore the loads. This coupling becomes increasingly important for high-aspect-ratio swept wings because bending can produce significant changes in twist and spanwise loading.

The literature review traces aerostructural optimization from early low-fidelity approaches. Early work combined methods such as lifting-line aerodynamics with beam or finite-element structural models. Later work demonstrated that sequential aerodynamic and structural optimization can be suboptimal because neither discipline sees the full multidisciplinary tradeoff. In particular, aerodynamic optimization alone does not account for structural benefits associated with changing the lift distribution, while structural optimization alone cannot tailor the structure to produce an aerodynamically favorable deflected shape.

The paper then discusses the transition toward higher-fidelity CFD and finite-element models. By the time of this work, aerodynamic shape optimization using Euler and Navier–Stokes CFD with hundreds of design variables had become feasible, while increasingly detailed structural models were being used for structural sizing. However, optimizing either discipline independently still misses important tradeoffs involving span, sweep, thickness, structural weight, and aerodynamic drag.

A key enabling technology is the **coupled adjoint method**. Earlier work by Martins and collaborators established coupled aerostructural adjoints, while subsequent developments introduced scalable Newton–Krylov solution methods, Krylov coupled-adjoint solvers, and scalable derivative computations. These developments made it possible to calculate gradients for thousands of variables and models containing millions of degrees of freedom.

The authors position the present paper as the next step: applying these scalable methods to a realistic transport configuration with a substantially larger design space and multiple operating conditions.

### Aerostructural model

The baseline geometry is the **NASA CRM wing-body-tail configuration**, representative of a long-range, wide-body transonic transport aircraft. Because the CRM provides only the outer mold line, the authors construct their own internal structural wing box. It contains **38 ribs**, front and rear spars located at approximately 10% and 75% local chord, stringers, and vertical rib stiffeners.

The aerodynamic model uses the **Euler equations** rather than RANS. The flow is solved with the structured multiblock solver SUmb using a preconditioned matrix-free Newton–Krylov method. The authors explicitly acknowledge that RANS would provide a better representation of viscous and shock-related effects but was prohibitively expensive for this multipoint optimization at the time.

The structural model is solved using **TACS**. Because the thin-shell wing model can produce very poorly conditioned matrices, a parallel direct structural solver is employed. Aerodynamic loads and structural displacements are transferred between the noncoincident meshes using a consistent and conservative transfer scheme based on rigid links and virtual work.

For the reported optimizations, the coupled aerostructural system is solved using a **segregated Gauss–Seidel procedure**, although the framework also supports a fully coupled Newton–Krylov method.

Because Euler CFD does not directly provide viscous drag, the authors supplement the CFD pressure drag with an empirical viscous-drag estimate. This is important because otherwise the optimizer could exploit increased wing area or reduced chord without paying the corresponding skin-friction penalty.

### Coupled adjoint sensitivity analysis

A major computational contribution is the use of a **coupled aerostructural adjoint** to compute derivatives.

Instead of perturbing every aerodynamic and structural design variable individually, the adjoint formulation allows gradients with respect to hundreds of variables to be obtained at a cost largely independent of the number of design variables. This makes the high-dimensional optimization computationally feasible.

The coupled adjoint can be solved either through a segregated Gauss–Seidel approach or directly using a Krylov method. Importantly, the partial derivatives, mesh movement, coupling operations, and adjoint solution are implemented in parallel. The authors report that adjoint setup and solution cost approximately **35% and 60%**, respectively, of one aerostructural solution.

### Multipoint optimization problem

Rather than optimizing at a single cruise point, the authors use a **multipoint formulation**. Five cruise conditions and two maneuver conditions are included, together with an additional stability condition.

The five cruise cases vary Mach number and altitude around the nominal CRM design condition. The maneuver cases consist of a **2.5g maneuver at Mach 0.86 and 20,000 ft** and a **1.3g condition at Mach 0.85 and 32,000 ft**.

This multipoint treatment prevents the optimizer from creating a highly specialized wing that performs well at only one flight condition.

### Design variables

The optimization has a very rich design space. The geometric variables include span, sweep, chord, twist, and **160 local aerodynamic shape variables**. Structural sizing variables control the upper and lower skins, upper and lower stringers, ribs, rib stiffeners, and spars.

Each cruise and maneuver condition additionally has independent angle-of-attack and tail-rotation variables so that the aircraft can satisfy lift and pitching-moment requirements at every operating condition.

The complete formulation ultimately contains **476 optimization variables**.

### Constraints

The optimization includes **57 constraints**, covering geometry, aerodynamics, stability, trim, and structural integrity.

Geometric constraints maintain adequate leading- and trailing-edge thickness, wing area, fuel volume, wing-tip thickness, and space near the trailing-edge spar for control-surface actuation. The authors explicitly prevent the optimizer from generating geometrically attractive but impractical configurations.

Every cruise and maneuver condition is trimmed by enforcing both lift and pitching-moment constraints. A minimum **15% static margin** is also imposed.

Structural stresses are handled using **Kreisselmeier–Steinhauser (KS) aggregation**. With more than 50,000 shell elements, individually constraining every element stress would require far too many adjoint solutions. The KS functions therefore aggregate the stress constraints into a small number of smooth differentiable constraints.

### Optimization algorithm and computational cost

The optimization is performed using **SNOPT**, a gradient-based sequential quadratic programming optimizer, through the pyOpt interface.

This choice is driven largely by computational expense: individual aerostructural evaluations take minutes, making gradient-free approaches impractical for hundreds of variables. Coupling SNOPT with the adjoint method allows each complete optimization to be performed in approximately **36 hours**.

The calculations use **435 processors**, and the different flight-condition analyses are executed concurrently to reduce wall-clock time. The final problems contain 476 design variables and 57 constraints.

## Main results

The two objectives lead to noticeably different aircraft designs.

For the **minimum-TOGW design**, the optimizer increases wing span from approximately **58.7 m to 62.3 m**, raising aspect ratio from 9.0 to 10.1 while leaving planform area roughly unchanged.

Interestingly, the optimizer independently develops a **raked wing tip**. The authors interpret this as a passive load-alleviation mechanism: the locally increased sweep reduces the lift-curve slope near the tip, while aeroelastic deformation further unloads the tip at higher load factors. This allows aerodynamic efficiency and structural loading to be traded simultaneously.

The resulting TOGW design achieves:

- **4.2% reduction in takeoff gross weight**
    
- **6.6% reduction in fuel burn**
    
- roughly **20% reduction in average pressure drag**
    
- approximately **20.8% reduction in wing structural mass**.
    

The **minimum-fuel-burn design** behaves very differently. The optimizer substantially increases span to approximately **72.7 m**, increases exposed planform area by **16.2%**, and raises aspect ratio to **11.9**. It also reduces leading-edge sweep by more than 5°.

The aerodynamic benefit comes with a major structural penalty. The fuel-burn-optimized wing is substantially heavier because the larger span produces greater bending loads and requires thicker structural members. The total modeled wing structural mass increases by approximately **39.4% relative to the initial design**, while average pressure drag decreases by about **33%**.

Nevertheless, the aerodynamic benefit outweighs the structural penalty for the fuel-burn objective. The final design achieves an **11.2% reduction in cruise fuel consumption**, while TOGW remains essentially unchanged.

This is one of the paper's central findings: **the optimal wing depends strongly on what system-level quantity is being minimized**. Minimizing structural weight, aerodynamic drag, TOGW, or fuel burn does not lead to the same wing.

### Aeroelastic tailoring

The study also provides a good demonstration of why simultaneous aerostructural optimization is valuable.

The optimizer modifies the structural stiffness and aerodynamic shape so that the wing's deformation itself becomes part of the design strategy. At maneuver conditions, the lift distribution can shift inboard to reduce structural loads, whereas at cruise conditions the wing can retain a distribution that reduces induced drag.

The raked tip in the TOGW solution is particularly illustrative: it emerges because the optimizer simultaneously sees aerodynamic performance, structural loading, structural mass, and aeroelastic deformation. The authors argue that such passive load alleviation is difficult to obtain through sequential aerodynamic and structural optimization.

### Structural results

The structural sizing also changes significantly between objectives.

For the TOGW optimization, much of the weight saving comes from the **upper and lower skins and lower stringers**. In contrast, the fuel-burn design requires increased material across much of the structure, particularly the skins and rear spar, to support the substantially increased span.

The load cases affect different parts of the structure differently. The upper skin and stringers are particularly important for the **2.5g pull-up maneuver**, whereas the lower skin and stringers are driven more strongly by the **1.3g gust-type load case**.

## Limitations

The authors explicitly acknowledge several limitations.

First, the aerodynamics are based on **Euler CFD**, meaning viscous drag has to be estimated rather than directly computed. The authors note that RANS would better predict wave drag, viscous drag, shock position and strength, and shock-induced separation.

Second, the structural analysis assumes **linear structural response**. The large deflections observed during the 2.5g maneuver make this assumption questionable, and the authors suggest geometrically nonlinear structural analysis as a future extension.

The authors also identify the need for **buckling constraints** and suggest extending the framework to composite wing structures. Another challenge is defining realistic multipoint objectives: simply assigning weights to operating conditions may not accurately represent actual aircraft usage. They therefore suggest surrogate-based mission analysis as a future direction.

## Main conclusion

The paper demonstrates that large-scale, high-fidelity **simultaneous aerodynamic and structural optimization is computationally feasible** when scalable parallel analysis is combined with coupled adjoint derivatives and gradient-based optimization.

Perhaps the most important result is not simply the numerical reduction in fuel burn or TOGW, but the very different designs produced by the two objectives. The TOGW solution favors a moderately higher-aspect-ratio, lighter wing with passive load alleviation, whereas fuel-burn minimization favors a much longer, heavier wing because the reduction in aerodynamic drag compensates for the structural-weight penalty.

Quantitatively, the fuel-burn optimization reduces cruise fuel consumption by **11.2%**, while the TOGW optimization reduces TOGW by **4.2%** and fuel burn by **6.6%**. The fuel-burn-optimal wing has an **18% greater span and 76% greater structural mass than the TOGW-optimal wing**, yet consumes another **4.9% less fuel**.

The broader message is that **aeroelastic deformation should not merely be treated as something that must be corrected after aerodynamic design**. It can instead be exploited as a design mechanism through static aeroelastic tailoring, allowing structural stiffness, aerodynamic shape, planform, and load distribution to work together. This is especially relevant as transport aircraft move toward longer-span, more flexible wings.

