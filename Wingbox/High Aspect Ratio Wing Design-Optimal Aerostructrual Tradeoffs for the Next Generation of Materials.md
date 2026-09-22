## Paper summary

**Title:** _High Aspect Ratio Wing Design: Optimal Aerostructural Tradeoffs for the Next Generation of Materials_  
**Authors:** Graeme J. Kennedy, Gaetan W. Kenway, and Joaquim R. R. A. Martins  
**Conference:** 52nd AIAA Aerospace Sciences Meeting, AIAA SciTech, 2014  
**AIAA Paper:** 2014-0596  
**DOI:** 10.2514/6.2014-0596

### Overview

This paper investigates how **advanced structural materials change the optimal design of high-aspect-ratio transport-aircraft wings**. The authors compare three material systems:

- aluminum,
    
- conventional carbon-fiber-reinforced polymer (CFRP), and
    
- a hypothetical carbon-nanotube (CNT) composite with dramatically higher stiffness and strength.
    

Rather than simply replacing aluminum with a lighter or stronger material in an otherwise fixed wing, the authors **re-optimize the entire aerostructural design for each material**. Aerodynamic shape, wing span, structural sizing, and—for composites—ply-angle fractions are optimized simultaneously. Pareto fronts are then constructed between **takeoff gross weight (TOGW)** and **fuel burn**.

The central question is therefore not merely _which material is lighter?_, but rather:

> How does access to a better structural material change what the optimal aircraft wing should look like?

---

## Motivation

The paper begins from the observation that increasing wing aspect ratio reduces induced drag and can therefore reduce fuel burn. However, increasing span generally increases structural weight and flexibility. Consequently, fuel-burn minimization involves a fundamental tradeoff between **aerodynamic efficiency and structural weight**.

This coupling becomes particularly important for high-aspect-ratio wings because increased flexibility changes the aerodynamic loading. The authors therefore argue that aerodynamic shape and structural sizing should be optimized simultaneously. Doing so allows the optimizer to exploit structural flexibility to achieve **passive load alleviation and static aeroelastic tailoring**.

Another important motivation is aerodynamic fidelity. Previous Euler-based optimization produced unrealistic airfoil shapes because the Euler equations cannot adequately represent viscous effects associated with transonic shocks. The authors therefore adopt a two-level strategy:

**medium-fidelity panel aerodynamics → broad design-space exploration → RANS aerodynamics → high-fidelity refinement.**

This allows them to explore many material/objective combinations economically and then examine selected designs using RANS.

---

# Aerostructural analysis framework

The framework performs static aeroelastic analysis so that aerodynamic loads on the **deformed flying shape** are in equilibrium with structural forces. Both aerodynamic performance and structural constraints therefore depend on aeroelastic deformation.

Two aerodynamic fidelity levels are employed.

For the medium-fidelity calculations, the authors use **TriPan**, an unstructured three-dimensional panel method. Since the panel method directly predicts only induced drag, empirical models are added for viscous and compressibility drag. The aerodynamic linear system is solved using **PETSc and GMRES**.

For the high-fidelity calculations, the authors use **SUmb**, a structured finite-volume CFD solver capable of solving the Euler, Navier–Stokes, and RANS equations. The high-fidelity optimization in this paper uses RANS.

The structural analysis is performed with **TACS**, a parallel finite-element solver developed for thin-walled stiffened composite structures. The calculations in this paper use linear structural analysis, although the authors note that geometrically nonlinear analysis could become necessary for highly flexible wings.

---

## Fluid–structure coupling

Aerodynamic loads and structural displacements are exchanged between nonmatching meshes.

Structural displacements are extrapolated to aerodynamic nodes through rigid links. The same interpolation is then combined with the **principle of virtual work** to obtain a consistent transfer of aerodynamic forces back to the structural mesh.

An important detail is that the structural residual includes the aerodynamic follower forces. Consequently, its Jacobian contains not only the structural tangent stiffness matrix but also the derivative of the aerodynamic force with respect to structural displacement. This contribution makes the coupled system nonsymmetric, so the authors use GMRES rather than a conventional symmetric structural solver.

This aspect is particularly relevant to coupled aeroelastic adjoint formulations: the aerodynamic force itself depends on structural deformation.

---

# Coupled adjoint method

Because the optimization contains many design variables, finite-difference gradients would be prohibitively expensive. The authors instead use a fully analytic **coupled aerostructural adjoint**.

The adjoint is especially advantageous here because there are many design variables but comparatively few objective and constraint functions. Once the adjoint corresponding to a function is solved, its derivatives with respect to all design variables can be evaluated efficiently.

Both the nonlinear aerostructural system and the coupled adjoint system are solved using Krylov methods. For the primal problem, the authors use an approximate Newton–Krylov approach in which the off-diagonal discipline coupling terms are dropped from the preconditioner but retained in the actual matrix-vector products.

---

# QCRM wing

The baseline configuration is the **Quasi-Common Research Model (QCRM)**.

The QCRM has a planform similar to the NASA CRM but is not directly derived from the CRM flying shape. Importantly, it represents a jig-shape wing and therefore does not contain an implicit aeroelastic deformation. This makes it more convenient for aerostructural design studies.

The initial wing has approximately:

|Parameter|Value|
|---|--:|
|Semi-span|30 m|
|Root chord|12 m|
|Tip chord|2.75 m|
|Quarter-chord sweep|35°|
|Spar locations|15% and 65% chord|
|Number of ribs|44|

The structural model contains **31,130 third-order MITC9 shell elements, 131,630 nodes, and approximately 789,780 structural DOFs**.

The wing-box layout shown in **Figure 2 on page 7** contains the upper and lower skins, spars, ribs, and smeared stiffeners. Nonstructural leading- and trailing-edge surfaces are retained mainly to improve aerodynamic/structural load and displacement transfer.

---

# Structural parametrization

One of the more substantial contributions of this paper is its structural model.

Rather than explicitly modeling every stiffener, the authors employ a **smeared-stiffener approach**. The stiffener contribution is incorporated into the equivalent stiffness properties of each panel. This considerably reduces the finite-element resolution required while retaining the important structural effects of the stiffeners.

For composite wings, the exact stacking sequence is not optimized. Instead, the optimizer determines fractions of:

- 0° plies,
    
- +45° plies,
    
- −45° plies,
    
- 90° plies.
    

The ±45° fractions are constrained to maintain a balanced laminate. This provides some ability to perform **aeroelastic tailoring through material orientation** without solving the discrete stacking-sequence problem.

---

# Structural constraints

The structural design is constrained by both **failure and buckling**.

For aluminum, failure is evaluated using a **von Mises stress criterion**. For the conventional composite and CNT composite, a maximum-strain criterion is used.

Buckling constraints account for:

- inter-stiffener skin buckling,
    
- stiffener buckling, and
    
- overall panel buckling.
    

The buckling model assumes approximately flat panels and simply supported panel boundaries.

The structural constraints are imposed at critical **+2.5g and −1g maneuver conditions**. Because applying individual constraints to every finite element would be computationally expensive, the authors aggregate the local failure and buckling constraints using **KS functions**.

---

# Materials investigated

The three materials have dramatically different properties.

The aluminum has E=70E=70 GPa and density 2780 kg/m32780\ \mathrm{kg/m^3}. The conventional composite has a longitudinal modulus of 128 GPa and density 1522 kg/m31522\ \mathrm{kg/m^3}.

The hypothetical CNT composite is deliberately extreme: its longitudinal modulus is assumed to be **1200 GPa**, with tensile strength of **6000 MPa**, while retaining the same assumed density of 1522 kg/m31522\ \mathrm{kg/m^3} as the conventional composite.

The CNT material therefore represents a thought experiment asking what aircraft design might look like if structural material properties improved by approximately an order of magnitude.

---

# Optimization problem

The authors formulate a multiobjective problem combining fuel burn and takeoff gross weight:

f=β FB+(1−β) TOGW.f=\beta\,FB +(1-\beta)\,TOGW .

Thus:

- β=0\beta=0 → minimum TOGW,
    
- β=1\beta=1 → minimum fuel burn,
    
- intermediate β\beta → compromises between the two.
    

This generates a **Pareto front** between aircraft weight and fuel consumption.

The representative mission is approximately that of a next-generation Boeing-777-sized aircraft:

- payload = **55,000 kg**
    
- range = **6000 nmi**
    
- cruise altitude = **36,000 ft**
    
- cruise Mach = **0.85**
    
- maneuver altitude = **12,000 ft**
    
- maneuver Mach = **0.75**.
    

Fuel consumption is estimated using the Breguet range relation. The aircraft L/DL/D is evaluated at the half-fuel-weight condition rather than integrating the varying aerostructural state throughout the complete mission.

---

# Design variables

The design space simultaneously includes aerodynamic geometry and structural sizing.

For the medium-fidelity optimization, geometric variables include eight twist variables, span scaling, chord scaling, and thickness scaling.

The RANS optimization adds **192 airfoil shape variables** controlled through an FFD volume, illustrated in **Figure 5 on page 13**.

Structural variables include panel skin thickness, stiffener thickness, stiffener height, and stiffener pitch. For composite designs, additional variables control the ply fractions. Fuel and panel-length consistency variables are also included.

This is therefore genuinely simultaneous **aerodynamic-shape + planform + structural-sizing + composite-tailoring optimization**.

---

# Medium-fidelity results

The first major result is extremely clear: as the objective shifts from minimum TOGW toward minimum fuel burn, **optimal span increases** for all three materials.

Figure 6 shows that progressively better materials also enable progressively longer wings.

The resulting aspect-ratio ranges are approximately:

- aluminum: **9.4–15.5**
    
- conventional composite: **10.9–16.5**
    
- CNT composite: **16.6–19.5**.
    

The fuel-burn-optimal medium-fidelity designs all have spans greater than **80 m**.

This exposes the central aerostructural tradeoff: increasing span reduces induced drag but increases structural weight. The authors note that the objective can therefore become quite flat with respect to span because the aerodynamic and structural effects oppose one another.

---

# Effect of advanced materials

The Pareto fronts provide a clear measure of the benefit of composites.

Relative to the minimum-TOGW aluminum design, the corresponding conventional composite design reduces TOGW by **8.4%**.

For the minimum-fuel-burn designs, conventional composite provides a **7.7% reduction in fuel burn** relative to aluminum.

Moving from conventional composite to the hypothetical CNT composite produces smaller additional improvements:

- **5.6% lower TOGW** for the minimum-TOGW design,
    
- **5.2% lower fuel burn** for the minimum-fuel-burn design.
    

This is surprisingly modest considering the enormous increase in CNT material stiffness and strength.

The reason is particularly interesting: **material properties are no longer the only limiting factor**. Minimum structural thickness constraints become active over large portions of the CNT wing, preventing the optimizer from fully exploiting the extraordinary material properties.

---

# Aeroelastic tailoring and passive load alleviation

All three material systems exhibit significant **passive maneuver load alleviation**.

At cruise, the spanwise lift distribution approaches an elliptical distribution. During the 2.5g maneuver, structural deformation shifts aerodynamic loading inboard, reducing the root bending moment.

The composite optimizer also modifies ply orientation. Larger-span wings tend to use more **0° material**, particularly near the root, while the tip regions contain greater fractions of ±45° plies. This changes torsional stiffness and helps control aeroelastic twist.

This is a useful example of **aeroelastic tailoring emerging directly from multidisciplinary optimization**, rather than prescribing a desired bend–twist coupling beforehand.

---

# Integrated MDO versus sequential optimization

The authors also compare their simultaneous aerostructural optimization with a sequential process in which structural sizing and aerodynamic optimization are performed separately.

The simultaneous MDO approach produces a better Pareto front. The sequential approach does not properly account for the influence of structural flexibility on aerodynamic performance and therefore cannot exploit aeroelastic tailoring to the same degree.

The authors consequently argue that comparing materials using suboptimal fixed designs can be misleading: **each material must be allowed to produce its own optimized wing** before its aircraft-level benefit is assessed.

---

# RANS-based optimization

The paper then repeats selected aluminum optimizations using the higher-fidelity **RANS aerostructural model**.

Two cases are considered:

- β=0\beta=0: minimum TOGW
    
- β=1\beta=1: minimum fuel burn.
    

The resulting designs are:

|Quantity|Min. TOGW|Min. fuel burn|
|---|--:|--:|
|TOGW|268,630 kg|290,206 kg|
|Fuel burn|74,242 kg|74,754 kg|
|Wing mass|26,567 kg|47,631 kg|
|L/D|20.13|21.87|
|Span|73.8 m|80.8 m|
|Wing area|431.35 m²|523.47 m²|
|Aspect ratio|12.62|12.45|

These values are reported in Table 4 on page 20.

The fuel-burn design has a span **7 m longer** and a wing area approximately **21.4% larger**. Its wing structure is also about **79% heavier** than the TOGW-optimal wing.

This is an excellent illustration of how aggressively fuel-burn minimization can trade structural mass for aerodynamic efficiency.

---

# An unexpected RANS result: the optimizer discovers stall

One of the most interesting findings occurs in the 2.5g maneuver for the minimum-TOGW RANS design.

Instead of relying entirely on aeroelastic washout to unload the wing tip, the optimizer discovers another mechanism: **stalling a large portion of the outer wing**.

At an angle of attack of approximately **8.6°**, a large region becomes separated. The resulting loss of outboard lift shifts the loading strongly inboard and dramatically reduces bending loads.

From the mathematical optimization problem's perspective, this is advantageous because no constraint prohibits stall.

From an aircraft-design perspective, however, it is undesirable: the separated flow would likely be unsteady, could produce buffet, and would reduce outboard control-surface effectiveness.

This is a particularly important methodological lesson from the paper:

**An optimizer will exploit any physically available mechanism that improves the objective unless the formulation explicitly prevents undesirable behavior.**

The authors therefore conclude that a **stall constraint** should be incorporated in future optimization formulations.

---

# Another important limitation: fixed cruise altitude

The RANS optimization also exposes a weakness in the mission formulation.

Initially, the nominal “fuel-burn-optimal” design actually produces slightly _higher_ fuel burn than the TOGW design because both are evaluated at a fixed altitude of 36,000 ft. The much larger fuel-burn wing has substantially lower wing loading and therefore prefers a higher operating altitude.

When altitude is varied afterward, the fuel-burn design performs best at approximately **39,000 ft**, where its fuel burn becomes **3.7% lower** than the TOGW design.

The authors therefore recommend making cruise altitude—or a surrogate representing its effect—a design variable in future optimization.

---

# Main conclusions

The paper arrives at several strong conclusions.

First, **simultaneous aerostructural optimization is important for high-aspect-ratio wing design**. It produces better Pareto tradeoffs than sequential aerodynamic and structural optimization because it can exploit static aeroelastic tailoring and passive load alleviation.

Second, advanced composite materials improve both structural weight and fuel consumption. Relative to aluminum, the conventional composite achieves approximately **8.4% lower minimum TOGW** and **7.7% lower minimum fuel burn**.

Third, spectacular improvements in material properties do **not necessarily translate into equally spectacular aircraft-level performance improvements**. Despite the assumed order-of-magnitude improvement in stiffness and strength, the CNT composite yields only another 5–6% improvement because minimum-gauge constraints become dominant.

Finally, a remarkably consistent design trend appears across all materials:

> **Minimum-fuel-burn wings are longer, heavier, thinner, more flexible, and more lightly loaded than minimum-TOGW wings.**

As the structural material improves, the optimizer takes advantage of it primarily by allowing **larger spans and higher aspect ratios** rather than simply reproducing the same wing at lower structural weight. The medium-fidelity CNT fuel-burn design reaches a span of almost **97 m**.

In that sense, the paper's most useful result is that **better materials change the optimal architecture of the wing, not merely its mass**.