At a high level, we are solving a consistency (fixed-point) problem where all components weights, aerodynamics, mission fuel and engine sizing must be mutually consistent with the maximum takeoff weight MTOW.

Symbolically, we have:

$$
x = \mathcal{F}(x)
$$

where $x$ is expressed as:

$$
x = [ W_{MTOW}, W_{wing}, W_{tails}, W_{eng}, W_{fuel}, geometry, drag, engine, state,...]
$$

The code drives the vector x to a fixed-point via successive subsystem updates. 

## Initial guess

To avoid terrible starting points, the following are done

	1.) Breguet-style range estimate to seed fuel fraction
	2.) LoD, TSFC, $\gamma$ rough estimates to seed drag and thrust
	3.) Tail and wing weights, and spans proportional to payload and maneuver loads

 These serve as simple closed-form physics heuristics that prime the fixed-point iteration. A more detailed discussion on the initialization can be found in [[Initialization]]
 
##  [[Sizing loop  Block Gauss-Seidel]] (successive substitution with relaxation)

In each pass, the loop updates the subsystems sequentially using the mist recent values. For example, fuselage -> wing geometry and loads -> wing weights -> tails -> fuel tanks -> gear -> drag and trim -> engine sizing -> mission integration -> weight update

Why Gauss-Seidel ? Because each block uses fresh outputs from blocks updated earlier in the same iteration, wing sizing uses the newest MTOW and dynamic pressure; engine sizing uses the latest drag and LoD; weight update uses all latest component weights

Why not Block-Jacobi ? Jacobi would recompute. every block from the previous iterations state and only then commit all updates together. 

To stabilize the solution, a scalar relaxation factor $$\tau \in (0,1 ] $$ is applied when updating key states, notably MTOW:
$$
x^{k + 1} = \tau \tilde{x}^{k +1} + (1 - \tau)x^k
$$

where $$ \tilde{x}^{k+1}$$ is the raw update produced by the current pass. 

The routine sues a schedule:
	1.) Early iterations use wrlx1 -> more damping and safer
	2.) Middle iterations use wrlx2 -> less damping, faster
	3.) Later iterations sue wrlx3 -> more damping again to settle

This results is the classic successive substitution with relaxation to control oscillations in coupled aero-weights-engine loops. 

The scalar consistency condition here is essentially the weight balance: the MTOW implied by all component models must equal the MTOW we assume to size them. The residual is

$$
\mathcal{R}(W) = W - \Phi(W)
$$
At each iteration, the geometry (S, b, box locations), loads, components weights, fuel fractions along the mission, drag LoD, engine size/performance states, and then MTOW and weight fractions. 

## Convergence test

Convergence is declared when the max relative change in MTOW versus the last three iterates falls below tolerW:

$$
\epsilon = max (|\frac{W_k - W_{k-1}}{W_k}|, |\frac{W_k- W_{k-2}}{W_k}|, | \frac{W_k - W_{k-3}}{W_k}|) \leq tolerance
$$

Tracking three lags helps catch light oscillations. 