This section describes the initialization block in _size_aircraft! :

## Weight/structures feasibility

```sh
Whtail = 0.05 * Wpay / parg[igsigfac]
Wvtail = Whtail
Wwing = 0.5 * Wpay / parg[igsigfac]
```

	Assigns nonzero tail/wing weights as fractions of payload. 
	Why: Prevents structural fractions from being zero. Otherwise fsum might exceed 1 or weight updates might divide by zero. 
	MDO mapping: Restoring feasibility of the structural discipline constraints (i.e., wings and tails must carry loads and have non-zero weights)


## Aerodynamic feasibility

```sh
LoD = 18.0
TSFC = 1.0 / 7000.0
ffburn = min((1.0 - exp(-Rangetot * TSFC / (V * LoD))), 0.8 / (1.0 + freserve))
```
	 Role: Uses the Breguest equation surrogate to guessa plausible fuel fraction. 
	 Why: Ensures $L/D$ and fuel burn fractions are in the right ballpark so mission equatons can run. 
	 MDO mapping: Restoring feasibility of the aerodynamics <-> mission coupling (gives mission anslysis a consistent fuel trajectory)


## Mission Feasibility

```sh
interp_Wfrac!(para, ipclimb1, ipclimbn, ffuelb, ffuelc, iafracW, ffuel)
interp_Wfrac!(para, ipcruise1, ipcruisen, ffuelc, ffueld, iafracW, ffuel)
interp_Wfrac!(para, ipdescent1, ipdescentn, ffueld, ffuele, iafracW, ffuel)

```

	Role: Creates an initial weight fraction profile across climb, cruise and descent. 
	Why: Prevents infeasible jumps in mission weight (i.e., negative fuel)
	MDO mapping: Restoring feasibility of the mission trajectory constraint (smooth weight evolution across phases). 


## Propulsion Feasibility

```sh
pare[ieFe, iprotate] = 2.0 * Wpay
pare[ieu0, iprotate] = 70.0
M2des = 0.6
pare[ieM2, ipstatic:ipcruisen] .= M2des

```

	Role: Seeds thrust levels and fan-face mach numbers with safe defaults. 
	Why: Ensures the engine cycle solver ([[enginecal!]]) starts from a consistent thermodynamic state and doesnt choke right away. 
	MDO mapping: Restoring feasibility of the propulsion discipline, i.e, making sure compressor/turbine balance has a starting point. 


## Geometry and Stability Feasibility

```sh
Sh = (2.0 * Wpaymax) / (qne * htail.CL_max)
Sv = (2.0 * Wpaymax) / (qne * vtail.CL_max)
```

	Role: Picks tail areas large enough to trim at maneuver loads. 
	Why: Avoids initial trim infeasibility
	MDO mapping: Restoring feasibility of the aero-structural trim consistency constraint. 
## Coupling Feasibility

```sh
WMTO = (Wpay + fuse.weight + Wwing + Whtail + Wvtail) / (1.0 - fsum)
```

	Role: Computes an initial MTOW consistent with guessd component fractions. 
	Why: Provides a self-consistent starting value for the central cupling variable
	MDO mapping: Restoring feasibility of the weight balance consistency constraint acorss disciplines. 