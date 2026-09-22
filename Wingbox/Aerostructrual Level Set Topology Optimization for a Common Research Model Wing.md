## Paper summary

**Title:** _Aerostructural Level Set Topology Optimization for a Common Research Model Wing_  
**Authors:** Peter D. Dunning, Bret K. Stanford, and H. Alicia Kim  
**Conference:** 10th AIAA Multidisciplinary Design Optimization Conference, 2014  
**AIAA Paper:** 2014-0634  
**DOI:** 10.2514/6.2014-0634 ([The University of Aberdeen Research Portal](https://abdn.elsevierpure.com/en/publications/aerostructural-level-set-topology-optimization-for-a-common-resea?utm_source=chatgpt.com "Aerostructural level set topology optimization for a common research model wing"))

## Overview

This paper develops a three-dimensional level-set topology-optimization framework for the internal structure of the NASA Common Research Model wingbox.

The method differs from conventional rib, spar, and component-level topology optimization because the optimizer can distribute material throughout the complete three-dimensional wingbox without prescribing the number or placement of ribs and spars.

The framework includes:

- a level-set topology representation;
    
- an unstructured three-dimensional optimization grid;
    
- fixed-grid finite-element analysis;
    
- Doublet Lattice Method aerodynamics;
    
- coupled aerodynamic–structural equilibrium;
    
- automatic angle-of-attack adjustment for lift–weight trim;
    
- structural body forces;
    
- conservative aerodynamic–structural transfer;
    
- coupled adjoint shape derivatives;
    
- single and multiple load-case optimization.
    

The objective is to minimize structural compliance rather than mass. The structure is subjected to combinations of:

- aerodynamic lift;
    
- structural self-weight;
    
- maneuver load factors;
    
- a ground taxi-bump load.
    

The principal physical finding is that flight and ground loads favor conflicting material distributions:

- flight conditions favor adding material outboard because its inertia provides relief against aerodynamic bending;
    
- the taxi-bump condition favors removing outboard material because tip mass increases the ground-load bending moment.
    

A multiple-load design with 75% weight on steady flight and 25% weight on the taxi-bump case provides the best compromise among the tested combinations.

# Motivation and literature context

The paper begins by arguing that topology optimization is the least restrictive form of structural optimization because it does not require designers to define the structural layout in advance.

Earlier aircraft applications had generally restricted the topology design space.

## Ground-structure and predefined-layout methods

Balabanov and Haftka used truss topology optimization for a wing, but the set of possible members was restricted by the predefined ground structure.

Other studies used SIMP optimization while preserving an assumed rib-and-spar architecture. Such formulations optimize material inside a predetermined structural concept rather than allowing a completely new wingbox architecture to emerge.

## Local component optimization

Topology optimization had also been used for:

- individual wing ribs;
    
- rib reinforcement;
    
- upper-skin reinforcement;
    
- plate-like wing structures;
    
- multi-material wing concepts.
    

These studies are useful for improving individual components but do not determine the load path of the complete wingbox.

## Earlier aerostructural topology optimization

Early topology studies often computed aerodynamic pressure for an assumed fixed wing shape. The pressure was then applied to the structural model without updating it as the wing deformed.

The authors stress that this is inadequate for flexible swept wings because:

- lift deforms the wing;
    
- bending produces twist;
    
- twist changes the aerodynamic loading;
    
- the new loading changes structural deformation.
    

The resulting optimum can therefore depend on whether aerodynamic–structural feedback is included.

The paper discusses James and coauthors’ concurrent SIMP aerostructural optimization, which optimized both wing twist and structural topology. That approach demonstrated the benefit of multidisciplinary optimization but produced substantial regions of intermediate density that were difficult to interpret as a discrete structure.

This motivates the use of a level-set method, which defines an explicit material boundary and naturally produces solid–void designs with comparatively sharp interfaces.

# Research gap

Previous level-set wing studies were limited in several ways:

- topology optimization was applied only to local structural regions;
    
- aerostructural coupling was neglected;
    
- implementation was restricted to regular Cartesian grids;
    
- design domains were limited to simple rectangular or cuboid geometries;
    
- angle of attack was fixed;
    
- lift–weight trim was imposed as a separate constraint;
    
- body-force loading was omitted.
    

A realistic CRM wingbox is tapered, swept, and geometrically nonuniform. A level-set formulation based only on a regular Cartesian grid does not conform naturally to this geometry.

The key numerical contribution of this paper is therefore a level-set method that operates directly on an **unstructured three-dimensional grid fitted to an arbitrary wingbox domain**.

# Level-set topology representation

The structural boundary is represented as the zero contour of an implicit level-set function.

The sign of this function identifies:

- material;
    
- structural boundary;
    
- void.
    

Unlike SIMP, the design does not rely primarily on continuously varying physical-density variables. Instead, optimization moves the material boundary through a fictitious time domain.

This produces a clearer solid–void interpretation than a density design containing large gray regions.

## Topological changes

The implicit-boundary representation allows existing holes to:

- change shape;
    
- merge;
    
- disappear.
    

However, the implementation cannot automatically create new holes. Consequently, the initial structure is seeded with regularly distributed spherical cavities.

This makes the final topology dependent on the initial hole pattern.

# Fixed-grid finite-element analysis

The same hexahedral grid is used for:

- finite-element analysis;
    
- representation of the level-set field;
    
- evolution of the structural boundary.
    

The mesh remains fixed during optimization. The structural boundary moves through the elements.

## Cut elements

An element intersected by the boundary contains both solid and void regions. Its stiffness is approximated using the fraction of the element occupied by material.

Each hexahedron is divided into 24 tetrahedra to calculate this volume fraction. The 24-tetrahedra decomposition is selected to reduce directional bias, although it increases computational cost.

Elements completely outside the material boundary are retained with a very small stiffness rather than deleted. This ersatz material prevents disconnected components from producing rigid-body modes and singular stiffness matrices.

## Boundary accuracy

The authors acknowledge that volume-fraction stiffness interpolation gives reduced accuracy in boundary elements. This is important because the level-set evolution is driven by sensitivities evaluated at the structural boundary.

To improve the boundary sensitivity, Gauss-point sensitivities from neighboring elements are interpolated to the boundary using weighted least squares.

# Level-set evolution on an unstructured grid

Implementing a conventional level-set method on an unstructured mesh requires new procedures for:

- signed-distance reinitialization;
    
- boundary-velocity extension;
    
- spatial gradients;
    
- stable upwind updates.
    

## Fast-marching method

The boundary sensitivity provides a normal velocity only at the structural interface. To update the full level-set field, that velocity must be extended to the remaining grid nodes.

The paper develops a fast-marching method for the unstructured three-dimensional mesh. Information propagates outward from the known boundary values to neighboring nodes.

The same framework is used to reinitialize the implicit function as a signed-distance field.

## Upwind gradient calculation

On a regular grid, an upwind gradient can be selected using forward or backward differences. This is less direct on an unstructured mesh.

The authors identify the attached element from which information is flowing toward each node and evaluate the local level-set gradient using that element’s shape functions.

This promotes stability in the explicit boundary evolution.

## Obtuse-angle problem

Obtuse angles in unstructured elements can violate the causality assumptions behind fast marching.

The implementation partially addresses this by removing local points that create large angles in the gradient approximation. The authors explicitly characterize this as a heuristic rather than a generally robust solution.

## Time-step selection and convergence

The fictitious-time step is limited by a CFL-type stability condition.

Optimization stops when the maximum relative change in compliance over the previous ten iterations falls below a specified threshold. For the CRM cases, the convergence tolerance is 8×10−48\times10^{-4}.

# Aerostructural optimization problem

The objective is to minimize the total structural compliance of the wingbox.

The applied load contains:

- aerodynamic lift;
    
- wingbox self-weight multiplied by the flight load factor.
    

For flight conditions, angle of attack is adjusted so total lift equals the load-factor-scaled aircraft weight.

The total aircraft weight is divided into:

- variable wingbox weight;
    
- fixed weight representing the remainder of the aircraft.
    

This creates several coupled feedback mechanisms:

1. Changing topology changes stiffness.
    
2. Changing stiffness changes wing deformation.
    
3. Wing deformation changes aerodynamic loading.
    
4. Changing topology also changes wingbox weight.
    
5. Changing weight changes the lift required for trim.
    
6. The required lift changes angle of attack.
    
7. Angle of attack changes aerodynamic pressure and compliance.
    

For the taxi-bump condition, aerodynamic loads and the trim requirement are omitted.

# Aerodynamic model

The aerodynamic loads are computed using the Doublet Lattice Method.

The wing planform is divided into aerodynamic boxes with control points at the three-quarter-chord locations. The method calculates pressure differences from the local downwash.

Downwash includes contributions from:

- built-in camber and twist;
    
- root angle of attack;
    
- structural deformation.
    

The aerodynamic model is linear, subsonic, and potential-flow based. It does not resolve:

- viscosity;
    
- boundary layers;
    
- shock waves;
    
- flow separation;
    
- stall;
    
- transonic nonlinearities.
    

Although the CRM is nominally a transonic configuration with a cruise Mach number of 0.85, this study uses the DLM as a computationally efficient aeroelastic load model rather than a high-fidelity transonic CFD model.

# Aerodynamic–structural transfer

The aerodynamic and structural meshes are coupled using the Finite Plate Spline method.

A flat-plate finite-element interpolation model is constructed between:

- the DLM box centers;
    
- selected structural nodes.
    

This generates transfer operators that:

- map aerodynamic pressure to work-equivalent structural forces;
    
- map structural displacement to aerodynamic downwash.
    

The transfer is constructed to maintain work equivalence between the two meshes.

The authors validate:

- the structural finite-element model;
    
- the DLM implementation;
    
- the complete coupled model;
    
- the Finite Plate Spline transfer.
    

NASTRAN results are used as the comparison reference.

# Treatment of trim

Instead of making root angle of attack an independent optimization variable with a separate lift equality constraint, the authors derive it directly from:

- current structural deformation;
    
- current wingbox weight;
    
- required load factor;
    
- aerodynamic influence coefficients.
    

Therefore, every structural design is automatically evaluated at the angle of attack required to satisfy lift–weight equilibrium.

This is important because topology changes the wing mass. A lighter wing requires less lift, which reduces the trim angle of attack and aerodynamic loading.

The trim model does not include:

- pitching-moment equilibrium;
    
- tail aerodynamics;
    
- tail rotation;
    
- aircraft longitudinal stability.
    

It is a wing-only vertical-force trim condition.

# Primary and adjoint solutions

## Primary aerostructural analysis

The coupled system could be assembled into one linear system containing an aerodynamic stiffness contribution. However, that contribution is dense, whereas the structural stiffness matrix is sparse.

The authors instead use a partitioned iterative procedure:

1. initialize aerodynamic loading without deformation feedback;
    
2. solve the structural system;
    
3. update aerodynamic loading using the deformed wing;
    
4. repeat until the load vector converges.
    

If the iteration begins to diverge, under-relaxation is introduced. The selected relaxation factor places 25% weight on the newest aerodynamic load and 75% on the previous load.

The paper notes that this approach is efficient but may become unstable for very flexible wings.

## Coupled adjoint analysis

A coupled adjoint method computes the compliance shape derivative.

The derivative includes the effects of changing topology on:

- stiffness;
    
- structural body force;
    
- aerodynamic deformation feedback;
    
- wingbox weight;
    
- trim angle of attack;
    
- aerodynamic pressure;
    
- total compliance.
    

The adjoint system is solved using the same iterative strategy and under-relaxation employed for the primary analysis.

The sensitivities are verified against finite differences.

# CRM model

The NASA CRM wing used in the paper has:

|Parameter|Value|
|---|--:|
|Aspect ratio|9|
|Taper ratio|0.275|
|Sweep|35°|
|Nominal cruise Mach|0.85|
|Dynamic pressure|5,897 Pa|
|Wingbox location|12–71% local chord|
|Fixed aircraft weight|500 kN|

Each half-wing must support:

- 250 kN of fixed aircraft weight;
    
- the weight of its own wingbox.
    

## Material

The nominal material is aluminum:

|Property|Value|
|---|--:|
|Young’s modulus|68.95 GPa|
|Poisson’s ratio|0.3|
|Density|2,800 kg/m³|

However, the actual optimization uses only **10% of the nominal modulus and density**.

The authors introduce this scaling because the solid hexahedral mesh cannot resolve thin shell-like skins and members typical of a semi-monocoque wingbox. Without scaling, the resulting solid structures would be excessively heavy and would require unrealistically large trim angles of attack.

Therefore, the optimized masses and structural layouts should not be interpreted as direct predictions for a real aluminum CRM wingbox.

# Computational discretization

The structural mesh contains:

- **150,300 hexahedral elements**;
    
- **166,160 nodes**;
    
- 15 elements through the wingbox depth;
    
- 30 elements along the chord;
    
- 334 elements along the span.
    

All degrees of freedom at the wing root are fixed.

The DLM mesh contains:

- 20 boxes in the chordwise direction;
    
- 100 boxes in the spanwise direction;
    
- 2,000 aerodynamic boxes in total.
    

Aerodynamic loads are transferred to 1,705 selected nodes on the upper structural surface. Deformation information is obtained from both the upper and lower surfaces when converting structural response to downwash.

The outermost structural-element layer is always retained. The upper and lower portions of this layer act as continuous wing skins and prevent holes from opening in the aerodynamic surface.

# Initial design

The initial design fills the wingbox with material and introduces regularly distributed spherical holes.

These holes are necessary because the implemented boundary-evolution method can move, merge, or remove existing holes but cannot nucleate new cavities.

The optimization is therefore not globally topology-independent: its final structure can depend on:

- initial hole number;
    
- initial hole size;
    
- initial hole placement.
    

# Single-load results

## Steady level flight

The steady-flight case uses a load factor of 1.

The optimized topology:

- adds material toward the wingtip;
    
- removes material from the inboard region;
    
- develops modest inboard variations in skin thickness.
    

The design converges in **48 iterations**.

### Why material accumulates near the tip

Adding mass near the tip initially appears counterintuitive. However, under positive-g flight, structural body force acts downward while aerodynamic lift acts upward.

Outboard mass therefore provides **inertia relief** by opposing aerodynamic bending.

This reduces compliance even though the structure becomes locally heavier.

### Why inboard material is removed

Removing material decreases total wingbox weight. This reduces:

- lift required for trim;
    
- root angle of attack;
    
- aerodynamic pressure;
    
- compliance.
    

Thus, compliance can improve both by increasing selected outboard mass and decreasing overall structural weight elsewhere.

### Aeroelastic tailoring

The steady-flight topology shows little significant aeroelastic tailoring. The ratio of wingtip deflection to wingtip twist changes by only approximately **2.8%** from the initial to the optimized design.

The principal drivers are instead:

- inertia relief;
    
- total-weight reduction;
    
- trim-angle reduction.
    

## +2.5g pull-up maneuver

The pull-up topology is very similar to the steady-flight solution.

It also:

- retains or adds material outboard;
    
- removes material inboard;
    
- shows relatively small changes in skin thickness.
    

The similarity occurs because the primary body-force and aerodynamic loads both scale approximately with the maneuver load factor.

## −1g push-over maneuver

The push-over solution is also broadly similar to the other flight cases, with the expected reversal in signs for quantities such as angle of attack.

Again, both the body force and much of the aerodynamic loading scale with the load factor, so the structural trends remain similar.

# Taxi-bump result

The ground case uses a −2.5g taxi-bump load.

Only structural body forces are applied:

- no aerodynamic lift;
    
- no aeroelastic coupling;
    
- no trim condition.
    

The resulting topology is fundamentally different from the flight designs.

It:

- removes material from the outboard wing;
    
- adds or retains material inboard;
    
- reinforces the root region against bending;
    
- shows much less local variation in skin thickness.
    

Under the taxi bump, outboard mass increases the bending moment rather than providing relief. The optimizer therefore removes tip mass.

The absence of local skin-thickness variation suggests that those variations in the flight solutions are partly caused by aerostructural coupling.

The taxi-bump optimization converges slowly and is terminated after **400 iterations** before satisfying the formal convergence criterion, although compliance is changing only slightly by that point.

# Conflict between flight and ground loads

The single-load results reveal a fundamental conflict:

|Load type|Preferred outboard material|
|---|---|
|Positive-g flight|Add material for inertia relief|
|Taxi bump|Remove material to reduce inertia loads|

A design optimized only for flight may therefore perform poorly on the ground. Conversely, a taxi-bump-optimized wing can have poor flight compliance.

This motivates the multiple-load study.

# Multiple-load optimization

The multiple-load objective combines:

- steady-flight compliance;
    
- taxi-bump compliance.
    

A weighting factor η\eta controls their relative importance:

- η=1\eta=1: pure flight optimization;
    
- η=0\eta=0: pure taxi-bump optimization.
    

Five weightings are evaluated.

|Flight weight η\eta|Flight compliance|Ground compliance|Wingbox weight|
|--:|--:|--:|--:|
|1.00|23.0 kN·m|39.8 kN·m|93.8 kN|
|0.75|27.6 kN·m|9.0 kN·m|77.5 kN|
|0.50|44.0 kN·m|5.2 kN·m|161.8 kN|
|0.25|46.4 kN·m|3.5 kN·m|153.6 kN|
|0.00|50.4 kN·m|3.2 kN·m|151.9 kN|

The response is strongly nonlinear with respect to the load-case weighting. A 50–50 weighting does not produce a balanced midpoint between the pure-flight and pure-ground designs.

## Weightings of 0.50 and 0.25

These solutions resemble the taxi-bump optimum:

- outboard material is removed;
    
- ground compliance approaches its minimum;
    
- flight compliance becomes much larger.
    

The compliance values for the two load cases differ by approximately an order of magnitude. The authors conclude that these weightings do not give a useful compromise.

For the 0.50 case, flight compliance actually increases during optimization even while the combined weighted objective improves.

## Weighting of 0.75

The η=0.75\eta=0.75 case produces a distinct compromise topology.

Material is removed along much of the span, but material remains near the tip leading edge.

Compared with the pure-flight optimum:

- flight compliance increases by approximately **20%**;
    
- taxi-bump compliance decreases by approximately **77%**;
    
- wingbox weight decreases from 93.8 to **77.5 kN**.
    

This design has the lowest wingbox weight among all reported optimized configurations.

The flight compliance is approximately three times the ground compliance, a much closer balance than the solutions with lower flight weighting.

The authors regard η=0.75\eta=0.75 as the best compromise among the tested cases.

# Aeroelastic behavior of the compromise design

In the η=0.75\eta=0.75 design, substantial material is retained near the leading edge of the wingtip.

This moves the elastic axis forward and increases the natural washout of the swept wing.

The washout:

- lowers the outboard effective angle of attack;
    
- reduces tip pressure;
    
- shifts lift inboard;
    
- reduces wing-root bending moment;
    
- decreases compliance.
    

The DLM pressure distributions confirm lower tip-leading-edge pressure than in the pure-flight optimum.

This provides the paper’s clearest evidence of useful aeroelastic tailoring. Unlike the single-flight optimum, the multiple-load design appears to exploit stiffness placement and elastic-axis movement to alter the aerodynamic load distribution.

# Why conventional ribs and spars do not emerge

The optimized structures are very different from conventional semi-monocoque wingboxes.

They mainly consist of large solid and void regions rather than recognizable ribs and spars.

The paper offers several explanations.

## Objective dominated by inertia and total weight

Compliance minimization with structural self-weight strongly rewards:

- placing mass where it provides inertia relief;
    
- removing mass where it raises the trim load;
    
- moving global mass rather than creating local members.
    

The trim angle depends heavily on total wingbox weight, which is a global quantity and may not encourage localized rib-like features.

## Missing constraints

Real ribs and spars perform functions not represented by compliance alone.

The problem omits:

- stress constraints;
    
- local and global buckling;
    
- skin stability;
    
- aeroelastic stability;
    
- flutter;
    
- preservation of aerodynamic shape;
    
- fuel storage;
    
- control-surface support;
    
- systems installation;
    
- damage tolerance;
    
- manufacturing constraints.
    

These requirements would likely encourage more conventional internal members.

## Coarse fixed outer layer

The outer layer is forced to remain solid and contributes substantially to overall stiffness because the mesh is relatively coarse.

This can reduce the need for internal ribs and spars. A finer mesh would make the fixed skin layer thinner relative to the wingbox and might change the optimized interior.

## No hole nucleation

Because new holes cannot be created, the optimizer’s ability to reorganize topology is restricted by the initial spherical cavities.

Different starting designs could produce different solutions.

## Solid-element limitation

The hexahedral mesh cannot efficiently represent thin structural sheets. Conventional wingboxes rely heavily on thin skins, webs, stiffeners, and discrete joints.

The optimized solid-like volumes therefore reflect both the mathematical problem and the chosen discretization.

# Limitations

The major limitations are:

- low-fidelity linear DLM aerodynamics;
    
- no viscous or transonic CFD effects;
    
- linear structural response;
    
- compliance-only objective;
    
- no explicit volume or mass constraint;
    
- no stress constraints;
    
- no buckling constraints;
    
- no flutter or divergence constraints;
    
- no dynamic gust analysis;
    
- simplified force-only trim;
    
- no pitching-moment or tail trim;
    
- no fuel, engine, control-surface, or landing-gear loads;
    
- fixed root boundary;
    
- artificially reduced material stiffness and density;
    
- coarse solid-element mesh;
    
- permanently solid outer element layer;
    
- no automatic hole creation;
    
- dependence on the initial topology;
    
- heuristic treatment of obtuse unstructured-grid elements;
    
- iterative coupling that may become unstable for very flexible wings.
    

Because of these limitations, the numerical weights and topologies should be interpreted as exploratory optimization results rather than practical CRM wingbox designs.

# Main conclusions

The paper makes four principal contributions.

1. **Unstructured three-dimensional level-set optimization**
    
    The method can operate on a mesh fitted to an arbitrarily shaped wingbox rather than requiring a regular Cartesian design domain.
    
2. **Coupled aerostructural shape sensitivities**
    
    The adjoint derivative includes stiffness, body force, aerodynamic feedback, structural weight, and angle-of-attack trim effects.
    
3. **Automatic lift–weight trim**
    
    The root angle of attack changes with topology and deformation so that every flight design satisfies vertical-force equilibrium.
    
4. **Demonstration of conflicting load requirements**
    
    Flight and taxi-bump conditions produce fundamentally different optimal distributions of outboard material.
    

The pure-flight designs add tip material for inertia relief, whereas the taxi-bump design removes tip material to reduce bending. A multiple-load optimization with 75% weighting on steady flight produces the strongest compromise:

- only 20% more flight compliance than the flight-only optimum;
    
- 77% lower taxi-bump compliance;
    
- the lowest reported wingbox weight;
    
- evidence of beneficial aeroelastic washout and inboard load redistribution.
    

The paper’s most important physical message is:

> Structural mass is not always purely detrimental under flight loading. Its spanwise placement can provide inertia relief, but the same outboard mass can become highly unfavorable during ground loading.

The methodological message is that aerostructural topology optimization must include both body forces and representative flight and ground conditions. Optimizing only aerodynamic flight loading can produce a structural layout that performs poorly when the aircraft is on the ground.

The paper is available here: [20140011903.pdf](sandbox:/workspace/scratch/ab005ac218af/upload/20140011903.pdf).