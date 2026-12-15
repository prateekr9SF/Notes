## Authors

Lyu and Martines 2014

## Research objective and contribution

The central objective is to investigate how aerodynamic efficiency, longitudinal trim, static stability, structural loading, and planform geometry interact during the optimization of a BWB. 

The authors argue that minimizing aerodynamic drag alone is insufficient for designing a practical BWB. Unlike conventional aircraft, the BWB lacks a horizontal stabilizer, so the wing and centerbody must simultanesouly generate lift, maintain longitudinal trim, and provide sufficient static stability. 


They identify several limitations in earlier studies, particularly the use of inviscid Euler-based CFD, which can produce unrealistic pressure recovery and optimized airfoil geometries. 

Their contribution is a systematic series of high-fidelity aerodynamic optimization studies using RANS CFD and discrete adjoint derivatives. Rather than presenting one optimized aircraft, they progressively introduce different design variables and constraints to quantify their effects. 

The paper addresses four main questions:

- How much drag reduction is possible through simultaneous airfoil-shape and twist optimization ? 
- What aerodynamic penalties arise from enforcing longitudinal trim and static stability ? 
- How do wing bending-moment constraints affect the optimal spanwise lift distribution ?
- What additional benefits result from planform and multipoint optimization ? 

## Geometric design variables

The authors consider 273 primary design variables in their shape-and-planform formulation. 

- Airfoil shape 240 -> Modify sectional camber and thickness
- Wing twist 10 -> Redistribute spanwise lift
- Sweep 7 -> Modify outer-wing planform
- Chord 7 -> Modify local chord lengths
- Span 7 -> Modify outer-wing span distribution
- Alpha 1 -> Satisfy cruise lift
- Target MAC 1 -> Maintain MAC compatibility

The centerbody planform remains fixed, and planform optimization is restricted to the outer 60% of the span. 

The authors also investigate CG location as an additional variable in selected studies. 

## CFD fidelity and convergence

The optimization mesh contains approximately 2.92 million cells. A grid convergence study compares it against meshes as large as 187 million cells. 

The selected mesh differs by approximately three drag counts from the finest-grid result. This represents a deliberate compromise between numerical accuracy and optimization cost. 

The full-turbulent adjoint differentiates both the mean-flow and SA equations, rather than freezing the turbulence model during sensitivity calculations. 

### Optimization formulation

The general aerodynamic optimization problem can be summarized as


![[Screenshot 2026-11-23 at 12.26.48 PM.png|347]]

This presents the combined constraint set investigated across the studies; not every constraint is active in every case. 

The geometric constraints include minimum thickness, internal volume, and restrictions on LE and TE deformations. 

### Longitudinal static stability

The static margin is defined as $$K_n = \frac{CM_{\alpha}}{CL_{\alpha}}$$
The authors compute the stability derivatives using finite differences with and angle of attack perturbation of 0.1 degrees. 

They impose a minimum positive static margin of 1% in Study 3. This introduces substantial computational expense because evaluating the static margin gradient requires additional flow and adjoint solutions. 

## Structural loading approximation

The authors constrain the bending moment at the aircraft center plane, using it as a surrogate for structural weight. This is an important methodological limitation: the optimization does not compute structural stresses, displacements, structural sizing, or aeroelastic deformation. 

# Detailed results of the optimization studies

The paper's principal contribution lies in its six sequential optimization studies. Each study isolates a different aspect of the BWB aerodynamic design problem. 

## Study 0: Twist optimized baseline

Before conducting the main studies, the authors optimize the initial wing twist distribution while holding the airfoil sections fixed.  This reduces the drag by approximately nice counts relative to the untwisted geometry. 

The resulting configuration becomes the common baseline for subsequent comparisons. 

## Study 1: Simultaneous airfoil shape and twist optimization

The first study minimizes drag using 240 airfoil shape variables, 10 twist variables, and angle of attack, subject to lift and geometric constraints. 

Results correspond to a 29.7% reduction in drag at the design condition. 

The improvement comes from two principal mechanism:

- First, airfoil shape optimization weakens or eliminates much of the upper-surface shock, substantially reducing transonic wave drag.

- Second, twist optimization redistributes the spanwise lift toward a nearly elliptical distribution, improving aerodynamic efficiency. 

- An interesting finding is that the optimum has approximately 5 degree of twist near the Yehudi break, where the baseline exhibits a strong shock. The authors emphasize that airfoil shape and twist should be optimized simultaneously because their effects are coupled. 

- A separate optimization with fixed twist produces only 1.4 drag counts worse. However, this comparison starts from an already twist-optimized baseline. 

- Limitation: The design is not longitudinally trimmed. Its low drag therefore does not represent a complete feasible aircraft design. 

## Study 2: Longitudinal trim constraint

The authors next introduce the $C_M = 0$ requirement at the nominal cruise condition, keeping the CG fixed at 40% MAC. 

The optimizer must now find an aerodynamic configuration that balances pitching moment without relying on control-surface deflection at the design point. 

The resulting drag coefficient increases by about 5.6%

The optimized design achieves trim through two mechanisms:

- Airfoil reflex: The trailing edge sections are reshaped so that the aft portion generates less lift, changing the chordwise pitching moment distribution. 

- Wingtip unloading: The wingtip develops approximately 3 degrees of washout, reducing lift on the aft-swept outboard wing. 

The authors explain that the unloaded outer wing acts analogously to a horizontal tail in establishing longitudinal trim. 

The authors also perform a Mach sweep from 0.6 to 0875, trimming the aircraft through rear-centerbody control surface deflection. 

## Study 3: CG location and static margin constraint

This study examines the tradeoff between CG placement, trim drag, and longitudinal static stability. The authors first optimize three fixed CG positions: 30%, 40% and 50% MAC.

Moving the CG aft reducces the pitching moment that must be balanced through aerodynamic shaping. Conseuently, the optimizer requires less reflext and wingtip washout. 

However, the static margin decreases, eventaulayy, becoming negative. The authors therfore allow the CG to vary between 30% and 50% MAC while imposing $$K_n \geq 0.01$$
By doing so, the optimized CG moves to 47% MAC, with the static-margin constraint active at its lower bound. 

This configuration achieves a nearly elliptical lift distribution while satisfying both trim and static stability. 

The authors identify study 3 as the lowest-drag configuration among their trimmed, statically stable designs. 

## Study 4: Center -plane bending-moment constraint

The fourth study investigates how structural loading restrictions change the optimal aerodynamic lift distribution.

Because there is no structural model, the authors use the center-plane bending moment as a surrogate for structural weight. 

They consider three limits relative to the twist-optimized baseline: 100% of baseline, 80% of baseline and 60% of baseline. 

As the bending moment limit becmoes more restrictive the optimizer shifts aerodynamic loading inboard. 

This reduced the moment arm of the distributed lift and cosequently lowers the center-plane bending moment. 

However, the resulting spanwise loading moves away frm the nearly elliptical distribution assciated with low induced drag. 

![[Screenshot 2026-11-23 at 1.14.13 PM.png]]

The figure above demonstrates the corresponding spanwise loading changes. Under the most restrictive bending-moment constraint, the wingtip develops negative lift. 

The authors conclude that the tradeoff between aerodynamic performance and bending moment is substantial. Determining the appropriate bending-moment limit requires a full aerostructural optimization, which they explicitly leave outside the scope of this work. 

## Study 5 Planform optimization

The fifth study introduces additional freedom in outer-wing sweep, chord, and span, while retaining trim and bending-moment constraints. 

The optimized geometry exhibits:

- Approximately 4 degrees less outer-wing sweep. 
- Approximately 3% greater wingspan
- A relatively straight outer-wing leading edge
- A reduction in drag from 0.00972 to 0.00962 compared with Study 2

The increase in span helps reduce induced drag, but further span growth is limited by bending moment and the additional vicious drag associated with increased wetted area. 

The improvement is modest, but it demonstrates that planform variables provide additional design freedom beyond local airfoil shaping and twist. 

## Study 6: Multipoint optimization

Review this later

## Principal conclusions

- First, airfoil shape optimization is essential for transonic BWB performance. Much of the drag improvement comes from reshaping the pressure distribution to waken shocks, not simply from optimizing spanwise loading. 

- Second, trim and static stability impose meaningful aerodynamic penalties. The lowest-drag aerodynamic configuration is necessarily practical. A feasible BWB requires coordinated selection of airfoil reflex, twist, wingtip loading, and CG location. 

- Third, the optimal spanwise loading depends on structural constraints. Nearly elliptical loading is attractive aerodynamically, but imposing lower bending moments moves lift inboard and increases drag.

- Fourth, optimizing the CG can recover much of the trim penalty. Allowing the CG to move aft while maintaining a 1% static margin produces the best-performing trimmed and stable configuration in the study. 

- Fifth, multipoint optimization broadens the high-efficiency operating region. The optimized configuration sacrifices a small amount of nominal performance in exchange for improved behavior over neighboring Mach numbers and lift coefficients. 





