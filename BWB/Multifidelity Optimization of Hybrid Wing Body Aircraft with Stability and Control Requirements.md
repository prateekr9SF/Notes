# Authors

Thomas Reist, David Zingg, Mark Rakowitz, Graham Potter and Sid Banerjee

## Central Idea

The paper develops a multifidleity MDO framework that integrates high-fidelity RANS-based aerodynamic shape optimization with conceptual-level aircraft weight and balance models to design hybrid wing body aircraft satisfying stability and control requirements. 

Two directional control architectures are investigated: 
- winglet mounted rudders
- centerbody-mounted vertical fins with rudders. 

The authors demonstrate that both configurations can satisfy the investigated stability and control requirements. However, takeoff rotation authority is particularly restrictive design constraint, imposing significant penalties on aerodynamic performance. 

This study also demonstrates that narrowing the centerbody can substantially improve aircraft performance by reducing structural weight and cruise drag. 

- MTOW reductionL 10%
- Cruise drag reduction 15%
- Increase in L/D: 7%

Maximum reported improvements from adopting narrow-centerbody configurations. 

## Optimization problem

The objective is an equally weighted combination of normalized maximum takeoff weight and cruise drag $$ min J(x) = \frac{1}{2} \frac{MTOW}{MTOW_{ref}} + \frac{1}{2}\frac{D}{D_{ref}}$$
This formulation accounts for both aircraft weight and aerodynamic efficiency, rather than exclusively minimizing cruise drag. 


Design variables include the span, chord, sweep, taper, twist, Dihedral and sectional shape. 

Additional design variables control the winglet or vertical fin geometry, angle of attack, and control surface deflections. 

## Constraints

The optimization considers three operating points:

- Cruise: Lift equals aircraft weight, pitching moment equilibrium, and a minimum static margin of -4% MAC relaitve to the aft CG. 
- Minimum control speed on ground proxy: Sufficient lateral control authority to maintain equilibrium with one engine operative. 
- Takeoff rotation: Sufficient nose-up pitching moment to achieve a prescribed rotational acceleration. 

The negative static-margin allowance is noteworthy: the authors permit longitudinally unstable configurations within prescribed limits. 

## Key findings

### Winglet mounted versus centerbody mounted rudders

The authors investigate two configurations:
- HWB100W: Winglet mounted rudders.
- HBW100F: Centerbody-mounted vertical fins with rudders.

The fin-equipped configuration achieves approximately:
- 2% lower MTOW
- 2.5% lower cruise drag
- 9.4% lower wing drag

The primary advantage of centerbody-mounted fins is that they decoupled the wing planform design from directional control requirements. Consequently, the optimizer has greater freedom to design a more efficient wing. 

## Impact of centerbody geometry

The authors identify excessive centerbody area aft of the passenger cabin as a major contributor to structural weight. 

They therefore investigate an alternative cabin arrangement. The narrower cabin produces a configurations closer to a lifting-fuselage aircraft than a classical HWB. 

## Impact of longitudinal static stability

The authors investigate the sensitivity of the optimized designs to the required static margin: $$K_n = \frac{x_{NP}- x_{CG}}{\overline{c}}$$
The static-margin constraint is varied between -8% and -1.5% MAC. 

For the wide-centerbody, winglet-equipped configuration, increasing the static-margin requirement results in higher aircraft weight and  lower aerodynamic efficiency. 

However, the more interesting finding is how the optimizer satisfies the static-margin constraint. 

The optimizer modifies the airfoil sections and pressure distributions to move the aerodynamic neutral point aft at the cruise design condition. 

This aerodynamic tailoring is highly sensitive to the operating Mach number. The resulting neutral-point movement is not maintained at lower speeds, making the solution impractical. 

## Sensitivity to center of gravity uncertainty

The authors also reoptimize selected configurations by perturbing the predicted CG location by $\pm 10\%$ MAC. 

The performance advantage of the narrow-centerbody configurations over the wide-centerbody configuration remains. 

## Principal scientific contribution

The paper demonstrates that the optimal HWB geometry cannot be determined from cruise aerodynamic performance alone. Off-design stability and control requirements can fundamentally dictate the optimal planform, centerbody geometry, weight, and spanwise lift distribution. 

In particular, the study establishes that:

Takeoff rotation authority, longitudinal stability, and centerbody structural weight are critical drivers of HWB aircraft design, potentially offsetting the aerodynamic benefits of the configuration. 








