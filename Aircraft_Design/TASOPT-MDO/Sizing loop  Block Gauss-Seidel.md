This is the main sizing loop for TASOPT

```sh
@inbounds for iterw = 1:itermax
	...
end
```

This is the MDA loop - the G.S iteration over all coupled sub-systems. 
	Each pass updates the coupled variables in sequence (not in parallel)
		Each discipline sees the latest values from the others, so this is Block Gauss-Seidel , not Jacobi. 

## Relaxation strategy

Early in the loop:

```sh
rlx = if iterw <= (initwgt == 0 ? 5 : 2)
    wrlx1
elseif iterw >= 0.75 * itermax
    wrlx3
else
    wrlx2
end
```

	The loop uses under-relaxation to stabilize convergence.
	This is a nonlinear solver preconditioner applied to the coupling variables (here, weights)
## Discipline Update order (the G-S sweep)

Each iteration is a full disciplinary sweep:
### Structures - fuselage feasibility
	````sh
	parg[igcabVol] = fusew!(...)
	```
	Fuselage sized based on payload, tnaks, tails, pressure. 
		Coupling varibales: payload, $\Delta p$, tail loads -> fuselage weight, cab volume

### Weights initialization/update
```sh
if (iterw == 1 && initwgt == 0)
    # crude split of MTOW fractions
else
    update_WMTO!(ac, rlx)
    update_weights!(ac, rlx)
end
```
	
		First iter: crude fractions
		Later: relaxed fixed point updated of MTOW and component weights. 
		MDO view: Enforcement of consistency constraint on weight balance.
### Wing geometry sizing
```sh
set_wing_geometry!(BW, CL, qinf, wing)
```
		Sizes wing planform from lift requirement
		Updates root chord, span, MAC
		Coupling: depends on current MTOW and aero CL

## Wing weights
```sh
	Wwing, ... = wing_weights!(wing, po, γt, γs, ...)
```

	Computes structural weights, panels, fuel capacity
	Coupling: uses wing geometry and loads

## Tail sizing
```sh
size_htail(...)
size_vtail(...) # OEI or fixed volume constraint
```

	HT sized for trim, VT sized for engine-out yaw moment. 
	Updates tail areas and weights. 

### Fuel tank sizing

```sh
if !(options.has_wing_fuel)
    tanksize!(ac)
    update_fuse!(ac)
    CryoTank.analyze_TASOPT_tank(...)
end
```
Ensures tank feasibility and mass properties.

### Drag and propulsion analysis
```sh
aircraft_drag!(ac, imission, ip, computes_wing_direct)
engine.enginecalc!(ac, case, imission, ip, initializes_engine, iterw)
engine.engineweight!(ac)
```

	Drag build up -> L/D
	Engine cycle siing for crusie thrust
	Engine weight computed
	Coupling: depends on aero (CD, CL) and weight (required thrust)
### [[Mission iteration]]
```sh
_mission_iteration!(ac, imission, Ldebug)
```
	Updates fuel burn, mission fuel weight

### Update weight fractions
```sh
	update_weights!(ac, rlx)
	```
		Re-compute MTOW with new component weights and fuel. 
### Convergence check
```sh
errw1 = (WMTO - WMTO1) / WMTO
...
errw = max(abs(errw1), abs(errw2), abs(errw3))
if (errw <= tolerW)
    Lconv = true
    break
end
```
	Checks if MTOW has stabilized over 3 lagged iteratons.
	MDO jagron: This enforces the consistency constraint residual.