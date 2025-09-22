This is the heart of the coupling. The following section describes how the weights are updated and how they feed back through BGS step. 

## Two update operators

### updateWMTO!(ac, rlx)

What it uses: current absolute component weights in parg/objects. 
	$$
	W_{sum} = W_{pay} + W_{fuse} + W_{wing} + W_{strut} + W_{ht} + W_{vt} + W_{eng} + W_{fuel} + W_{tesys} + W_{ftank} + W_{LG(nose)} + W_{LG-main}
	$$

Relaxed update of the MTOW is:

$$
W^{k+1}_{MTOW} \leftarrow \tau \frac{W_{sum}}{1 - f_{add}} + (1 - \tau) W^k_{MTOW}
$$


Then, in order to guard against impossible totals, the code computes fractions:

$$
f_{sum} = \sum_i f_i + f_{add} < 1
$$

Given everyone's current absolute weights, form a consistent total MTOW with under-relaxation. 

## update_weights!(ac, rlx)


## Where mission fuel enters and why it matters:

Inside the loop( after aero/engine/drag)
	1. mission_iteration!() integrates the profiles and sets the design mission fuel. 
	2. This is now copied into the shared pool: $$parg[igWfuel] = parm[imWfuel]$$ which then immediately changes the fuel fraction $f_{fuel}$. 
	3. update_weights!() then sues the new fuel fraction inside $f_{sum}$ to:
		1. recompute $W_{MTO}$ relaxed
		2. Rescale every component weight to keep the fractions consistent. 


## How this feeds back through the G-S sweep

Within iteration k:
1. Weights: First pass often calls update_WMTO!(sum -> MTOW) so geometry sees a coherent total.
2. Wing sizing: Uses current $W_{MTO}$ to set: $$ W_e = W_{MTO} \cdot para[iafracW, ip] $$ and then compute the span as: $$ S = \frac{W_e}{q_{\infty} C_L} $$ with $$ b = \sqrt(AR \cdot S)$$, leading to geometry and loads update.
3. Drag and Engine: New S, b -> new $C_D$, $L/D$ -> new thrust and TSFC from enginecalc!
4. Mission: New L/D, TSFC -> new mission fuel
5. Weights again: Update design mission fuel and then update weights as:
	1. update $W_{MTO}$ with under-relaxation.
	2. re-scale all component weights
6. Convergence check on $W_{MTO}$. If not converged, loop repeats, now growth updated weights driving step 2 again. 

The above steps describe a fixed point on $W_{MWO}$: $$ W_{MTO}^{k +1} = \mathcal{G}(W_{MTO}^k)$$

where $\mathcal{G}$ encapsulates wing sizing -> drag/engine -> mission fuel -> weight recompute