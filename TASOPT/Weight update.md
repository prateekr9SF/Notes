## First iteration

The first iteration is special. The code does not call update_WMTO() or update_weights(). It instead uses a crude analytical formula to select initial values of all weights. 

The overall logic is:

Step 1: Make crude initial guesses for structural weights. Here the code sets approximate values:
		$$ W_{htail} = 0.05 \frac{W_{pay}}{\sigma_{factor}}$$
		$$ W_{vtail} = 0.05 \frac{W_{pay}}{\sigma_{factor}}$$
		$$W_{wing} = 0.5 \frac{W_{pay}}{\sigma_{factor}}$$
		$$W_{strut} = 0$$
		$$W_{ftank} = 0 $$
		$$W_{eng} = 0$$
		There numbers have no physics in them, they simply provide a starting point that is large-enough to avoid impossible wing loadings. 
	Similar crude guesses are made for: 
		Inboard wing panel weight
		outboard wing panel weight
		fuel fraction profile 
		wing geometry
		tail area
		engine fan diameter, cooling parameters, etc

Step 2: After the initial guesses, the code assumes the following:
	assume engine weight is 8\% of MTOW
	assume fuel weight fraction based on Breguet range estimate
	assume landing gear and thermal system masses are known.

Thus $$ f_{sum} \approx 0.08 + f_{fuel, guess} + f_{gear} + f_{tesys} $$
Step 3: The first guess MTOW is computed using the fractional formula:
	This is the first and only time the system uses this simplified formula:$$W_{MTO} = (W_{pay} + W_{fuse} + W_{wing} + W_{strut} + W_{htail} + W_{vtail})
/(1.0 - fsum) $$

Let 
	$W_s$ = structural weight guess = wing + tails + fuselage. 
	$f_{sum}$ = estimated fraction of MTOW for engine + fuel + systems
Then:
$$W_{MTO}^1 = \frac{W_{pay} + W_{s}}{1 - f_{sum}} $$
	
This enforces the mass-balance equation: $$W_{pay} + W_{s} + W_{fuel} + W_{eng} + ... = W_{MTO} $$

But because $W_{fuel}$ and $W_{eng}$ are not known yet, fractions are used instead. 

This gives:
	First MTOW $\rightarrow$ approximate
	First $W_{eng} = f_{eng} \times MTOW$
	First $W_{fuel} = ffuel \times MTOW$

After this stage, the sizing loop proceeds. Crucially:
	No relaxation in the first iteration
	No Gauss-Seidel feedback yet
	First iteration is simply about creating a consistent starting point. 
## Second iteration

Starting from iterw = 2, TASOPT switches to the relaxed-point solver. The following two things change:
#### Now we use the actual computed weights, not crude guesses
	At the beginning of iteration 2, the code has obtained:
		updated wing weight
		updated structrual tail weights
		updated fuselage weights
		updated fuel weights (from mission)
		updated engine weight (from engine cycle)
		updated Wtank, Wtesys, landing gear weight
	These metrics are physics-based, not guesses. 

	
Now, the relaxed update is applied using update_WMTO() which computes: $$W_{sum} = W_{pay} + W_{fuse} + W_{wing} + W_{gear} + W_{eng} + W_{fuel} + W_{tanks} + W_{tesys}$$
Then relaxation gives: $$ W_{MTO}^{k+1} = (1- \omega) W_{MTO}^K + \omega \frac{W_{sum}}{W_{extra}}$$
which is the true fixed-point iteration. Here $W_{extra}$ is the HPE system weight fraction. 

In summary, this means:
	MTOW is no longer guessed. 
	MTOW is not solved analytically
	MTOW is updated iteratively using physics-based weights. 

## Update in second iteration and beyond

After all disciplines run again, the second weight update uses update_weights() which rescales each component's weight relative to the new MTOW: $$ W_{wing}^{k+1} = f_{wing} W_{MTO}^{k+1}$$
	and similarly for: 
		Engine
		Fuel
		Tanks
		Gear
		Tail
		Strut
	This keeps mass fractions self-consistent while the physics feeds back into them. 

## Summary

In the first iteration, TASOPT fakes component weights using simple proportional formulas and uses these to calculate as initial MTOW from a single algebraic equation. This is just to get the system into a numerically reasonable regime. 

In the second iteration and later iterations, TASOPT replaces the guessed weights with actual weights computed by the aerodynamic, structural, engine and mission models. MTOW is updated using a relaxed fixed-point update based on these real component weights. From this point forward, every iteration uses the most recent physics-based values, achieving convergence through nonlinear block Gauss-Seidel coupling with under-relaxation. 