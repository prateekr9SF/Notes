Feasibility restoration is a central idea in MDO. 

In optimization, we usually care about optimality. But before we can even optimize, we need the system of coupled constraints to be feasible - meaning that all disciplinary equation and consistency constraints can actually be satisfied simultaneously. 

In the aircraft case we have:

	Aerodynamics says: For this S and $C_L$, you need weight W.
	Structure says: For this paylaod and maneuver load, wing weight must be $\geq W_{wing}$. 
		Propulsion says: For this drag and LoD, thrust must be F, engine weight is $W_{eng}.
		Mission says: Given TSFC and LoD, fuel burn fracion is $f$. 
	
If the above conditions don't line up the design is infeasible. 

## Why Feasibility Restoration is needed ?

BGS only works if the starting point is close enough to feasibility. 
	If we initialize with wild guesses, each discipline may output nonsensical numbers, and he coupled iteration can diverge. 
	Feasibility restoration provides a physically consistent initial guess, even if it is crude. 

In TASOPT, 
		We use the Breguet range equation to get an initial fuel fraction profile.
		Set wing weight as a fraction of payload (0.5 $\times W_{pay}$) instead of 0.
		Guess LoD = 18, TSFC = 1/70000 so the propulsion block does not choke.

	These guesses may not e optimal but they ensure basc feasibility so that the iteration can refine. 

## Relevance to MDO/MDA

Feasibility restoration is the act of finding a point in the constraint space where discipline-level feasibility and coupling consistency are satisfied, or nearly so., before trying to enforce optimality. 

Many MDO architectures separate this step:
	MDO: You must solve the MDA (achieve feasibility) at every optimizer iteration. 
	IDF: You enforce feasibility with additional constraints instead. 
In both, you often need a feasibility restoration phase to pull the system back when coupling equations drift too far. 


Feasibility restoration in TASOPT is described further in [[TASOPT initialization]]



	