
A clean way to understand the TASOPT sizing routine is doing is to view it as solving a large, implicitly-defined system of coupled nonlinear equations through a fixed-point iteration. The mathematical structure becomes much clearer if we think of the aircraft not as a collection of separate calculations, but as a vector if unknowns that must satisfy a compatibility conditions imposed by the mission, aerodynamics, structures, weight build up, fuel burn and engine cycle. 

The key idea is that the main sizing routine attempts to find a state $x$ such that $x = G(x)$, where $G$ is the combination of all aircraft sizing disciplines acting in sequence. In other words, the results of a full wing-tail-engine-fuel-fuselage-mission analysis must equal the assumed inputs that were initially fed into those very same analyses. When this equality is achieved, the design is self-consistent, meaning the wing geometry implied by the weight matches the weight implied by the wing geometry, the fuel mass predicted by the mission matches the fuel mass assumes by the weight loop, the engine thrust required matches the engine sized, and so on. This is exactly the definition of a fixed point. 


To see the analogy with block Gauss-Seidel, imagine partitioning the full vector of aircraft state variables into discipline blocks: wing geometry, tail geometry, fuselage structure, fuel tanks, engine cycle, mission performance, and global mass properties such as MTOW and component weights. 

Each block contains its own internal equations, derived from aerodynamics, structural arguments, propulsion thermodynamics, and each block depends on variables from the others. In a classical Gauss-Seidel procedure for non-linear systems, the solver updates one block at a time, always using the most recently updated values of all other blocks, not the values from the previous global iteration. This is precisely what happens in TASOPT. 

The sizing routine begins a new iteration with a guess for the MTOW and geometry taken from the previous pass. It immediately uses this newest guess to compute fuselage structural requirements, then uses the resulting fuselage weight and moments in the wing sizing calculation.

The newly updated wing area and span are then used when calculating the pitching moment derivatives needed for horizontal tail sizing, and the updated tail area and volume are used when comparing fuselage bending relieve factors and cabin volume. At every step, the code does not revert to old values, its uses the newest numbers. This is the defining characteristic of a Gauss-Seidel sweep across disciplines. 

Because each discipline's outputs are fed forward into the the next discipline in the same iteration, the entire sweep defines a mapping $G(x^k)$. The mapping is non-linear because each sub-discipline involves nonlinear formulas: For example, wing structural weight depends on the square of the span, tail area depends on the inverse of the lever arm, fuel burn depends on TSFC and engine size, which themselves depend on the Mach number and throttle setting and OPR, and fuselage bending weight depends on both tail force and location of the engine weight. At the end of the sweep, the weight loop computes MTOW implied by these newly computed components.  If there were no relaxation, the next iterate would set $$ W_{MTO}^{k} = G_W(x^k)$$, where $G_W$ is the weight update component of the mapping. However, because fully updating can cause oscillation or divergence, the sizing routine introduces a relaxation factor $\omega$, so the update becomes $$ W_{MTOW}^{k+1} = (1 - \omega)W_{MTO}^{(k)} + \omega G_W(x^k)$$
This is the textbook form of relaxed fixed-point iteration, a nonlinear analogue of what is done in SOR methods for linear systems. The same damping effect occurs for the component weights in update_weights, where the new absolute weighs are not taken directly from the raw structural formulas but instead blended with their previous values. This blending turns the overall Gauss-Seidel sweep into a damped [[Gauss-Seidel method]], which greatly improves stability when the disciplines have strong coupling - e.g, when increasing the wing area reduces the wing loading, which reduces the structural weight, which increases fuel burn, which increases MTOW, which then feeds back into wing loading again. 

From a mathematical standpoint, the loop is attempting to solve a system of equation of the form $$F(x) = 0$$ which may represent structural equilibrium, trim conditions, mass balance, tank volume limits, takeoff performance requirements, and the compatibility of mission fuel burn with assumed fuel weight.  Converting this into a fixed-point form consists of writing $$x = G(x) := x - RF(x)$$
for some suitable relaxation operator $R$. Although the code does not explicitly form $F$, the sequence of routines set_wing_geometry(), wing_weights(), size_htail(), fusew(), enginecalc), mission_iteration(), update_MTO() and update_weights() -- all implicitly define a mapping $G$. 

The fixed point is reached when the updated MTOW and the updated component weights equal those assumed at the start of the iteration, i.e, when the loop no longer changes the state significantly. 

## State variables and convergence

Even though the code does not assemble them into a single vector, conceptually, the sizing routine is solving for a giant state vector $$ x = {W_{MTO}, W_{fuel}, W_{eng}, W_{wing}, W_{htail}, W_{vtail}, W_{fuse}, W_{gear}, S_{wing}, b_{wing}, c_{root}, c_{tip}, S_{h}, S_{v}, x_{wing}, x_h, x_v, Eng_{param}, W_{fuel}} $$

In simpler terms, the state variables fall into these broad groups:

### Global mass properties
	Maximum takeoff weight W_{MTO}
	Fuel weight W_{fuel}
	Propulsion-system weight W_{eng}
	Component weights (wing, htail, vtail, fusealge, tanks, gear, thermal systems)
	Their moments (spanwise longitudinal offsets like dxW, dyW).

These collectively must sum consistently to the MTOW. 

### Geometry variables
	Wing planform: area, span, chords, sweep, $\eta$, thickness ratios.
	Tail planform areas and volume coefficients
	Wingbox chord (cbox)
	Tank geometry
	Fuselage length and internal volumes
	Engine position
These are both inputs and outputs of structural and aerodynamic equations, so they are part of the fixed point state. 

### Mission state variables
	For each mission point i:
		CL(i), CD(i)
		Mach, altitude, temperature, density
		Weight fraction W_i/W_{MTO}
		Thrust per engine
		Fuel-burn distribution
The mission state is recomputed each iteration through mission_iteration(). 

### Engine and heat exchanger state
	OPR = LPC X HPC
	Tt4, Tt3, cooling-flow fractions
	HX areas, UA values, effectiveness
	Fan/diffuser Mach numbers
These are also revised each iteration through enginecalc() and hxdesign(). 

Inside each weight iteration:

1. The solver starts from a current guess for all variables
2. One discipline at a time recomputes a block of state values:
	1. Fuselage sizing recomputes fuselage mass + cabin volume
	2. Wing sizing recomputes area, span, moments, and loads
	3. Tail sizing recomputes HT/VT area and mass
	4. Engine sizing recomputes thrust, cycle state, and mass
	5. Mission solves fuel burn and flight conditions. 
3. After all disciplines are swept, the components weights no longer add up to the original assumed MTOW.
4. A weight update function adjusts MTOW to be consistent with the new weights
5. The next iteration uses this updated MTWO and geometry to repeat the loop. 

The loop continues until the MTOW stops changing. 

This is exactly a fixed-point solver: $$x^{(k+1)} = G(x^k)$$
### What values are actually changed in each iteration 

## Wing geometry is updated
	set_wing_geometry() sets:
		wing.layout.S
		wing.layout.span
		wing.layout.root_chord, break_chord, tip chord
		wing.layout.box_x
		Centroid offsets
	and wing_weights() updates:
		wing.inboard.weight
		wing.outboard.weight
		Structrual moments (dyW, dxW)
		Wing fuel capacity and fuel-moment arm
	These directly influences structrual loads, fuel capacity, MTOW, and drag. 
## Tail geometry and weight are updated
	size_htail() and the VT sizing logic update:
		htail.layout.S, vtail.layout.S
		Tail spans
		Tail weights
		Tail moment arms
	These feed fuselage bending trim, and CG calculations

### Fuselage geometry and structure update
		fusew! and update_fuse! update
			Cabin structrual thickness
			Fuselage mass
			Internal volume (to handle fuel tanks)
			Boundary layer drag parameters
	These change drag, bending moments, and center of gravity
### Engine cycle and mass update
		enginecalc! updates:
			Turbomachnery pressures, temperatures
			Cooling flows
			Fan diameters
			Thrust levels
			Engine mass
		engineweight() recovers final engine mass from cycle parameters
	Engine mass affects MTWO, wing loading, fuselage bending, tail size, and drag. 
### Mission fuel burn (biggest coupled element)
	_mission_iteration! recomputes:
		Cruise/fuel fraction
		Climb/descent weight fractions
		Thrust demand
		Operating points across mission
		Total fuel burn
	This updates the fuel weight and affects the MTOW balance equation. 


### Fixed-point mapping

In each iteration, the code produces: $$ W_{MTO}^{new} = \frac{W_{pay}, W_{wing}, W_{tail}, W_{eng}, W_{fuel}, W_{fuse}, W_{gear}, W_{systems}}{1 - f_{extra}}$$

	
where every component above depends on the previous MTOW.  Symbolically: $$ W_{MTO}^{(k+1)} = G_W(W_{MTO}^k)$$All other updated variables $S, b, Sh$ , fuel weight, engine size, satisfy: $$ x^{k+1} = G^{x^k}$$

While the convergence is defined over MTOW, the true state variable is huge. 

## How is convergence defined ? 

IN TASOPT, convergence is assessed using three successive MTOW updates:

$$ err_i = \frac{ W_{MTO} - W_{{MTO}_{i}}  } {W_{MTO}} $$

where 
	$W_{MTO,1}$ = previous iteration 
	$W_{MTO,2}$ = two previous iteration 
	$W_{MTO,3}$ = three previous iteration 

The error used is: $$ err = max(|err_1|, |err_2|, |err_3|)$$
this error metric detects oscillations, cycling, slow drift. 

Convergence of MTOW implies:
	components weights are consistent 
	wing/tail geomtry has stabillized
	engine mass and thrust match fuel burn requirements
	mission weight fractions are self-consistent
Even though only MTOW is monitored, convergnece of MTOW implies convergnece of all dependent state variabels. 

### Why is MTOW a sufficient convergence metric

	Because every subsystem used MTOW as an input:
		Wing area depends on MTOW
		Tail size depends on MTOW
		Fuselage bending loads depened on MTOW
		Engine size depends on thrust = f(MTOW/LoD)
		Fuel burn depends on MTOW
		Gear size depends on MTOW
And the sum of all components weights must equal MTOW

Thus MTOW acts mathematically as the contracting scalar in the fixed point map. 

If MTOW stops changing, all dependent components stabilize too. This makes MTOW an excellent monitor variable for convergence. 

The weight update scheme is explained  in [[Weight update]]

