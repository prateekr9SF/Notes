**Authors:** Timothy R. Brooks, Gaetan K. W. Kenway, and Joaquim R. R. A. Martins  
**Journal:** _AIAA Journal_, Vol. 56, No. 7, July 2018  
**DOI:** 10.2514/1.J056603

## Summary

This paper develops two publicly available **high-fidelity aerostructural benchmark models** based on the NASA Common Research Model (CRM): the **uCRM-9**, with aspect ratio 9, and the **uCRM-13.5**, with aspect ratio 13.5. The central motivation is that the standard CRM is fundamentally an **aerodynamic benchmark rather than an aeroelastic benchmark**. Its published wing geometry already represents the **deflected 1g cruise shape**, so directly treating that geometry as an undeformed structural configuration is inappropriate for aeroelastic analysis or aerostructural optimization.

The authors therefore reconstruct an **undeflected, or jig, configuration** of the CRM and develop a corresponding structural wingbox. They then create a second, substantially more flexible high-aspect-ratio version intended to represent future transport-aircraft wing concepts. Both models are intended as reproducible benchmark configurations for high-fidelity aerodynamic, structural, aeroelastic, and aerostructural optimization research.

## Motivation and background

The NASA CRM has become one of the principal benchmarks for transonic CFD because it represents a long-range twin-aisle transport aircraft and has been extensively used in the AIAA Drag Prediction Workshops. However, its wing was intentionally designed to correspond to its **aeroelastically deflected shape at the nominal 1g cruise condition**. This simplifies conventional aerodynamic CFD because the analyst does not have to compute structural deformation to recover the intended cruise shape.

This becomes problematic for multipoint aerodynamic optimization and especially for aerostructural optimization. Different operating conditions produce different structural deflections, meaning that a single prescribed flying shape cannot correctly represent the aircraft across its operating envelope. Previous CRM studies had also demonstrated that single-point aerodynamic optimization can produce poor off-design performance, motivating multipoint and multidisciplinary approaches.

The authors also emphasize the importance of **high-fidelity physics**. Lower-fidelity aerodynamic models can miss effects that an optimizer subsequently exploits. They cite previous work in which an Euler-based optimized wing performed worse than the initial design when subsequently evaluated using RANS because the Euler analysis did not capture shock-induced separation. This is particularly important for transonic aircraft because shock formation, separation, and buffet directly affect the practical design envelope.

A major additional consideration is **transonic buffet**. The authors use an established steady-CFD separation metric in which buffet onset for the CRM is associated with separated flow covering approximately 4% of the wing reference area. Earlier optimization studies showed that designs optimized without a buffet constraint could place their best aerodynamic operating point outside the required buffet margin. Consequently, buffet constraints are explicitly incorporated into the uCRM-13.5 design.

---

# Computational framework

The models are developed using the University of Michigan's **MACH high-fidelity multidisciplinary design optimization framework**. The framework combines RANS CFD, finite-element structural analysis, mesh deformation, aerodynamic–structural load/displacement transfer, geometric parameterization, adjoint sensitivity analysis, and gradient-based optimization.

### Aerodynamics

The aerodynamic solver is **ADflow**, a second-order finite-volume CFD solver for the steady RANS equations. The calculations in this paper use the **Spalart–Allmaras turbulence model**. ADflow computes quantities such as lift, drag, and pitching moment and uses a discrete-adjoint implementation based on automatic differentiation to efficiently obtain sensitivities with respect to large numbers of design variables.

### Structural analysis

Structural analysis is performed using **TACS (Toolkit for Analysis of Composite Structures)**, a parallel finite-element solver designed particularly for thin-shell aerospace structures. It calculates structural displacements as well as quantities such as material failure and buckling. TACS also provides adjoint structural sensitivities.

### Aerostructural coupling

The aerodynamic and structural systems are coupled using a **block Gauss–Seidel procedure**. ADflow calculates aerodynamic tractions, which are transferred to TACS. TACS calculates structural deformation, which is transferred back to the aerodynamic surface using rigid links. A mesh-deformation algorithm propagates these surface displacements through the CFD volume mesh, after which the aerodynamic solution is recomputed. This cycle continues until the coupled solution converges.

The framework also constructs a **coupled aerostructural adjoint**, including cross-disciplinary sensitivities, allowing gradient-based optimization with on the order of thousands of design variables.

### Geometry and optimization

Wing geometry is parameterized using **free-form deformation (FFD)**. The optimizer can modify airfoil cross-sectional shape, twist, and, where permitted, planform characteristics. A separate FFD controls horizontal-tail incidence for aircraft trim. The wing FFD contains 240 surface control points.

The optimization problems are solved with **SNOPT**, selected because the aerostructural optimization problem contains a large, sparse constraint Jacobian.

---

# uCRM-9

The first benchmark is the **uCRM-9**, an undeflected version of the conventional aspect-ratio-9 CRM wing.

The central design requirement is important: the **undeformed uCRM-9 jig shape should deform into the original CRM flying shape** at the nominal cruise condition of approximately **Mach 0.85 and CL=0.5C_L=0.5 at 37,000 ft**.

## Wingbox construction

Because detailed internal structures of modern transport aircraft are proprietary, the authors construct a representative wingbox based largely on publicly available information for the **Boeing 777-200ER**, which has broadly comparable size and performance.

The resulting CRM wingbox contains:

- upper and lower skins,
    
- two spars,
    
- **49 ribs**,
    
- an engine mounting panel,
    
- leading- and trailing-edge nonstructural masses,
    
- engine mass, and
    
- fuel mass.
    

The structural boundary conditions clamp the innermost rib at the symmetry plane while partially constraining the wing–fuselage junction. The initial FEM contains **10,285 shell elements and 156,826 degrees of freedom**.

## Structural representation and sizing

The wingbox is modeled using an **aluminum 7000-series alloy**. Instead of explicitly meshing individual blade stiffeners, the authors use a **smeared-stiffness/homogenized panel formulation**. The model accounts for several panel buckling mechanisms, including skin buckling between stiffeners, stiffener buckling, and coupled stiffener–skin buckling. These are aggregated using KS functions.

Structural sizing minimizes wingbox mass subject to failure and buckling constraints under **2.5g and −1g maneuver conditions**, with a safety factor of 1.5. Inertial relief includes structural mass, leading/trailing-edge masses, the engine, and fuel. The engine is represented by approximately **7,500 kg**, while as much as **55,000 kg of fuel per half wing** can be represented.

Structural design variables include panel thickness, stiffener thickness, stiffener height, and stiffener spacing. The authors explicitly note that this is an academic benchmark rather than a complete certification-level structural sizing exercise; taxi loads, roll maneuvers, and dynamic gusts, for example, are omitted from the uCRM-9 sizing.

## Recovering the jig shape

The most important part of the uCRM-9 development is the **inverse-design process**.

Starting from the original CRM flying shape, the authors iteratively determine an undeformed wing geometry such that applying the nominal cruise aerodynamic loads causes the wing to deform back into the original CRM shape.

The process alternates between:

1. estimating/updating the undeformed geometry,
    
2. applying aerodynamic loads,
    
3. calculating structural deformation,
    
4. comparing the resulting flying shape against the target CRM geometry,
    
5. changing the FFD geometry to reduce the discrepancy,
    
6. regenerating and resizing the wingbox, and
    
7. repeating the procedure.
    

After approximately **three outer iterations**, changes in the jig shape become negligible. The final two-wing wingbox mass is **23,916 kg**, close to the 22,988 kg obtained in an earlier independent CRM reconstruction by Klimmek.

## Verification

The authors then perform a coupled aerostructural analysis of the resulting uCRM-9 and compare its deformed state against a CFD analysis of the original CRM.

The pressure distributions agree closely. A small **0.04° angle-of-attack difference** is required to match lift, but the resulting drag coefficients differ by only **0.001%**, close to the solver tolerance. Pitching moment differs by approximately 4%.

The authors therefore conclude that the inverse-design process successfully generates an undeformed model whose aeroelastic flying shape accurately reproduces the original CRM.

A grid-convergence study using coarse, medium, and fine CFD/FEM grids also shows consistent aerodynamic and structural behavior. The fine CFD grid contains approximately **9.82 million cells**, and the corresponding structural model has approximately **572,000 DOFs**. Drag decreases systematically with refinement, and the solutions follow the expected Richardson-extrapolation trend for the second-order CFD discretization.

---

# uCRM-13.5

The second benchmark, **uCRM-13.5**, is substantially more ambitious. Rather than simply recovering an undeformed version of an existing flying shape, the authors develop a new **high-aspect-ratio transonic transport wing** through simultaneous aerodynamic and structural optimization.

Its aspect ratio is increased from **9 to 13.5**, while maintaining essentially the same wing reference area and preserving compatibility with the CRM fuselage, empennage, propulsion arrangement, wing loading, and landing-gear considerations.

The span increases from **58.76 m to 72.00 m**, taper ratio decreases from 0.275 to 0.250, and the quarter-chord sweep remains 35°. The wingbox topology remains broadly similar to uCRM-9, but the number of ribs increases from 49 to **58** so that approximately the same absolute rib spacing is retained.

Simply extending the uCRM-9 design does not work well because the increased span makes the wing much more flexible. The resulting aeroelastic deformation substantially changes its aerodynamic performance. The authors therefore perform a **full aerostructural optimization of both aerodynamic geometry and structural sizing**.

## Multipoint design problem

The optimization contains **10 flight conditions**:

- five cruise conditions,
    
- two buffet conditions,
    
- a 2.5g maneuver,
    
- a −1g maneuver, and
    
- a cruise-with-gust structural condition.
    

The five cruise points form a stencil in Mach–lift space around the nominal **Mach 0.85, CL=0.5C_L=0.5** condition. This is specifically intended to prevent the optimizer from creating a highly specialized wing that performs well at only one operating point.

Two additional conditions explicitly constrain buffet onset, including a 1.3g buffet margin. Structural sizing considers the positive and negative maneuver cases as well as a cruise gust case.

The optimization objective is **average cruise fuel burn across the five cruise conditions**, with equal weighting. The analysis also accounts approximately for drag from aircraft components omitted from the CFD geometry and includes structural and fixed aircraft weights in the mission calculation.

## Scale of the optimization

This is a very large high-fidelity MDO problem, containing **1,112 design variables** and **1,328 constraints**.

Design variables include:

- angle of attack at each operating condition,
    
- horizontal-tail incidence for trim,
    
- wing twist,
    
- 240 aerodynamic shape variables,
    
- panel thicknesses,
    
- stiffener thicknesses,
    
- stiffener heights,
    
- panel lengths,
    
- stiffener pitches, and
    
- nominal cruise lift coefficient.
    

The constraints include lift matching, zero pitching moment for trimmed flight, buffet limits, minimum leading-edge radius, minimum trailing-edge thickness, minimum rear-spar depth, required fuel volume, material failure, buckling, panel consistency, and structural adjacency/manufacturing constraints.

The geometric restrictions are particularly important because unconstrained aerodynamic optimization can otherwise exploit unrealistic features—for example, extremely sharp leading edges or excessively thin trailing edges.

---

# uCRM-13.5 optimization results

The optimization was run using **1,000 processors**, roughly 100 processors per flight condition, and required approximately **48 hours**. It was stopped after 200 major optimization iterations once improvements had become very small.

The optimized wing achieves a striking **20% improvement in fuel burn**, corresponding to approximately **21,048 kg**, relative to the nonoptimized high-aspect-ratio baseline.

The authors determine that most of this improvement comes from aerodynamic rather than structural changes. The simple stretched baseline has excessive wing-tip washout. Consequently, the outer wing carries too little lift and the inner wing must carry excessive lift, producing a strongly nonelliptical spanwise distribution. This increases induced drag and produces stronger inboard shocks and greater wave drag.

The optimizer twists the tips upward, generating a more nearly elliptical cruise lift distribution. It also reduces airfoil thickness, decreasing aerodynamic drag and reducing separation. The improved buffet behavior allows the aircraft to operate at a somewhat higher cruise lift coefficient and achieve a better lift-to-drag ratio.

Buffet constraints prove particularly important. The unoptimized uCRM-13.5's nominal cruise condition does **not** satisfy the required 1.3g buffet margin. After optimization, the operating envelope, buffet boundary, and region of low fuel burn are much better aligned. Across the defined performance integration region, average fuel burn decreases by **20.0%**.

Interestingly, the baseline has a somewhat larger region within 1% of its own minimum fuel burn, meaning its performance varies less relative to its own optimum. However, the optimized configuration still has lower fuel burn throughout the relevant region. The authors therefore select the aerostructurally optimized configuration as the final uCRM-13.5 benchmark.

# Main conclusions

The paper's central contribution is not simply an optimized aircraft wing; it is the creation of **two reproducible benchmark configurations specifically suitable for high-fidelity aeroelastic and aerostructural research**.

The **uCRM-9** solves a fundamental problem with using the conventional CRM for aeroelastic studies. It supplies an undeformed jig geometry and corresponding wingbox that deform into the familiar CRM flying shape at nominal cruise. Verification shows exceptionally close agreement with the original CRM aerodynamic solution, including a drag difference of only about **0.001%**.

The **uCRM-13.5** extends this concept to a next-generation, high-aspect-ratio transport wing. Its development demonstrates that simply stretching a conventional wing is inadequate because increased flexibility fundamentally changes the aerodynamic loading and structural response. Simultaneous aerodynamic and structural optimization is therefore particularly important for such highly flexible configurations.

The optimized uCRM-13.5 achieves a **20% reduction in average fuel burn** relative to its stretched baseline while satisfying structural and buffet-related requirements. The study also demonstrates two broader design lessons: **multipoint optimization is important for obtaining useful performance across an operating envelope, and buffet constraints must be explicitly considered when optimizing transonic wings**.

Finally, the authors make the uCRM-9 and uCRM-13.5 models publicly available. The dataset includes jig outer-mold-line geometries, wingbox geometries, CFD meshes at multiple resolutions, structural FEM meshes, boundary conditions, material properties, external mass distributions, and aerodynamic load files. The intent is for these models to serve as standardized benchmarks for future **aerodynamic, structural, static aeroelastic, dynamic aeroelastic, and aerostructural optimization studies**.

### Most important takeaway

The paper establishes the **uCRM family as an aeroelastic counterpart to the traditional NASA CRM aerodynamic benchmark**. The uCRM-9 provides a physically meaningful undeformed CRM wing, whereas the uCRM-13.5 provides a deliberately more flexible high-aspect-ratio configuration. Together they give researchers common geometry, structural models, loads, and meshes with which high-fidelity aeroelastic and aerostructural methods can be compared on a consistent basis.