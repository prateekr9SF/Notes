## Authors

Gray, Reist and Zingg 2021

# Central takeaway

The authors demonstrate that a regional-class hybrid wing body aircraft can achieve high aerodynamic efficiency while satisfying demanding stability, trim, and takeoff-control requirements. The key finding is that takeoff rotation requirements strongly influence the optimal aircraft geometry, but their aerodynamic penalties can be substantially reduced through telescoping nose landing gear, greater control surface authority, and increased geometric design freedom. 

# Objective and method

The authors optimize a 100-passenger HWB aircraft for the following mission:

- Range 2,000 nautical miles
- Cruise Mach 0.78 at FL360
- Objective: Minimize an equally weighted, normalized combination of cruise drag and maximum takeoff weight MTOW

They employ the jetsream multifidelity MDO framework, combining RANS aerodynamics, conceptual structrual-weight and propulsion models, discrete adjoint sensitivities, and SNOPT optimization. 

The optimization includes cruise and low-speed trim, longitudinal static-margin limits, directional control with one engine inoperative, and sufficient pitching acceleration during takeoff rotation. 

## Key findings

### Low speed stability imposes a measurable performance penalty

Adding a low-speed trimmed static-margin constraint of at least -4% increases cruise drag by 2.3%, MTOW by 0.82%, and mission fuel burn by 1.7%. 

The optimizer responds by moving the wing roots aft and modifying the wing planform to improve stability. 

### Takeoff rotation is a major design driver

Comparing designs with and without rotation constraint reveals:

- 3.8% higher cruise drag
- 5.1% higher MTOW
- 4.1% higher mission fuel burn

Without the rotation constraint, the optimized wingspan is only 34.12 m, compared with 43.98 m when rotation is enforced. 

The authors show that the aircraft must otherwise adopt longer, more swept wings and reposition control surfaces to generate sufficient pitching moment about the main landing gear. 

Introducing telescoping nose landing gear reduces cruise drag by 3.4%, MTOW by 3.2%, and mission fuel burn by 3.3% relative to the corresponding conventional gear configuration. 

### Greater geometric freedom provides further improvements

Increasing local control over twist and sectional shape fro 173 to 398 effective design variables produces an additional:
- 2.9% reduction in cruise drag
- 1.4% reduction in MTOW
- 2.2% reduction in fuel burn

The optimizer improves the blending between the centerbody and wing, reduces wetted area, and modifies the transition-region pressure distribution to generate a more favorable pitching moment during rotation. 

# Principal conclusions

The paper establishes that the most aerodynamically efficient BWB is not necessarily the practical one. Low-seed stability, directional control, and particularly takeoff rotation can substantially alter the optimal planform. 

The authors demonstrate that these penalties need not be addressed entirely through aerodynamic geometry. Mechanical design choices, especially telescoping landing gear, can relax competing requirements and allow more efficient aircraft configurations. 

The final design maintains a nearly elliptical cruise lift distribution while satisfying the imposed stability and control constraints.

# Limitations

Structural weights are estimated using conceptual-level models rather than detailed structural analysis. The paper does not demonstrate aeroelastic or flutter feasibility, and the authors explicitly note that some of the longer-wing configurations may encounter flutter difficulties. 

