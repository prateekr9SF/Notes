The mission stage is a disciplinary analysis that marches through the flight profile (climb -> cruise -> descent, plus reserves) and computes a self-consistent fuel burn and weight-versus-distance/time trajectory using current aero, propulsion and geometry states produced earlier in the same Gauss-Seidel sweep.

## New input each iteration
	Aero: CL, CD L/D, climb anlge, trim/NP from balance_aircraft!(), ambient at each mission point.
	Propulsion: Engine maps/states from engine.enginecalc! at the relevant points (TSFC or an equivalent fue flow model), OPR, un-choked regimes.
	Geometry weights: Current MTOW, component weights, and mission-point weight fractions para[iafracW, ip] (seded initially by Breguet/interp, then overwritten by the mission integration)
	Schedule/Targets: Total range, reserves and phase breakpoints
## Core numerics

At each mission point, it does a forward marching integration of fuel burn. The pattern is:
	1. Compute required thrust from flight mechanics.
	2. Compute fuel flow from the current propulsion state
	3. State update for weight and range/time
		1. Over a small step $\Delta t$ or $\Delta s$, update:
			1. $$ w \leftarrow W - \frac{dm}{dt} \Delta t \cdot g$$
			and accumulate distance to check the range target. This results in an updated weight profile across mission points.
		2. Phase transitions and reserves:
			1. It respects the climb/cruise/descent partitions and includes reserve fuel at the end. 
			2. If we model cruise-climb, it slowly reduced required thrust/drag with altitude changes across cruise.
		3. Fuel capacity/placement checks
			1. After the marching integration, the total burned fuel becomes parm```
			   ```sh param[imWfuel] , the design mission fuel. 
## Output
Design-mission fuel: This output is immediately copies to $$parg[igWfuel]$$ in the loop so the next [[weight updates]] the latest mission fuel. 

Updated weight fractions along the profile: $$ para[iafracW, ip] $$
replaces the initial interpolation. 

When the engine model is evaluated across points, you also keep engine diagnostics. 

## Where it sits in the G-S dataflow

Aero/drag and trim are refreshed -> engine sized at design point and off-design point -> mission integration computes fuel and mass trajectory -> weight update that refreshes the MTOW and al fractions with relaxation. 