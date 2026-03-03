## Abstract

The design of blended wing is challenging due to the tight coupling between aerodynamic performance, trim and stability. Other design challenges incldue the nature and number of the design variabels invoved, and the transonic flow conditions. 

The $C_D$ is minimized subject to lift, trim, static margin, and center plane bending moment constraints. 

The lowest $C_D$ among the trimmed and stable configurations is obtained by enforcing a $1\%$ static margin constraint, resulting in a nearly elliptical spanwise lift distribution. 

## Optimization problem formulation
### Objective function

For the optimization studies, we minimize the drag coefficient at the nominal cruise condition, subject to a $C_L$ constraint. The $C_D$ is given by the RANS solutions. The cruise $C_L$ is constrained to $C_L:0.206$. The chosen $C_L$ is similar to that of the first generation Boeing BWB [[Liebeck BWB]], assuming a cruise altitude of 35,000 ft and a cruise Mach of 0.85. 

Because both the $C_L$ and $C_D$ use the whole planform area as reference area, this results in a lower wing loading and lift coefficient. 

## Design Variables

A total of 240 shape variables are distributed on the lower and upper surfaces of the FFD volume. The large number of shape variables provides more degrees of freedom for the optimizer to exlore, and this allows us to fine tune the sectional airfoil shape and the $t/c$ at each spanwise station. 

The next set of design variables is the spanwise twist distribution. We use 10 sectional twist design variables. The center of the twist rotation is fixed at the reference axis, which is located at the quarter chaord of each section. The twist variables provide a way for the optimzier to minimize $C_{D_i}$ by controlling the spanwise lift distribution and a way to satisfy the center plane bending moment constraint. 

We also consider planform variables, which can contribute to the reduction of wave drag. The sweep angle, chord length, and the width of the centerbody are kept constant; only the planform variables of the outer wing are used as design variables.

The outer wing is defined as the outer 60% of the total span, where the wing-centerbody blending region ends. 

The outer wing is divided into seven sections. Each section has an indenpendent set of planform variables, which are the sweep angle, chord length, and the span of the section. 

At the conceptual and prlimianry design stages, the CG location should be optimzied subject to trim and longitudinal stability constraints to minimize the trim drag.  Thus we use the CG location as a design variable that is allowed to move between 30% MACH and 50% MAC.  In out case, this variable represents the CG of the centerbody and the associated systems and payload.  The CG of the wings is considered separately and is a function of the wing planform shape. 

We add some auxilary design variabels to facilitate the formulation of the optimization problem. The angle of attack variable ensures that the lift coefficient constraint can be satisfied. 

The angle of attack variable ensures that the $C_L$ constraint is satisfied. We use an individual design feasible approach to update MAC. This requires the addition of a target variable and a compatibility constraint. With the IDF approach the geometry manipulation and computation of MAC can be decoupled feom the aerodynamic solver. Therefore, the senitivity of MAC is also decoupled from the aerodynamic solver, which significantly simplifies the optimization problem. 

### Constraints

We implement several geometric constraints. First we imopose thickness constraints from the 5% chord at the LE to the 95% chord near the TE. A total of 400 thickness constraints are imposed in a 20 x 20 grid. The constraints have a lower bound of 70% of the baseline thickness and no upper bound. These constraints ensure sufficient height in the centerbody cabin and sufficient fuel volume. 

The LE thickness constraint allows for the installation of slats, and the TE thickness is limited due to manufacturing constraints. 

The total volume of the centerbody and the wing is also constrained to met the volume requirements for the cabin, cargo and systems such that each pair of shape variabels on the LE and TE can move only in opposite directions with equal magnitudes, so that twist cannot be generated with the shape design variabels. 

Because of the absence of a structrual model, we use the bending moment at the center plane as a surrogate for the structrual weight trade-off and to prevent unrealistic spanwise lift distributions and wing spans. 

In addition, the BWB has to be trimmed at each flight condition. Ideally, the aircraft is trimmed at the nominal cruise condition without requiring control surface deflection. 

There are several ways to trim a flying wing: 
	a) By unloading wingtip on a swept wing
	b) By adding reflex to the airfoils at the TE
	or by a combination of both. 

Longitudinal stability is also a particulalry important design consideration for the BWB configuration. With the absence of a coventional empennage, it is not immediately obvious how to best achive a positive static margin for a BWB aircraft. The goal is to maintain a positive static margin for all flight conditions. We constrainted the static margin to be greater thatn 1%. 

The static margin $K_n$ can be calculated as the ratio of the moment and the lift derivatives $$K_n = -\frac{C_{M_{\alpha}}}{C_{L_{\alpha}}}$$

We calculate the moment and lift derivatives using finite differneces with an angle of attack step size of 0.1 degrees. 

The static margin constraint incrus an additional computational cost. For each iteration, one additional flow solution and two additional adjoint solutions are required. Both the flow and adjoint solutions have to be converged more accurately than usualy to obtain an accurate static margin gradient.  This is particulalry important for static margin gradients with respect to shape variables because they have relatively small magnitudes comapred to other gradients. 

## Study 0: Baseline Optimization

To achieve a reasonable comparison for the optimization studies, we perform a baseline optimziation by minimizing drag with respoct t the spanwise twist distribution subject to a lift constraint. 

The airfoil profiles are the same as for the original geometry. The improved baseline has a drag nine counts lower than that of the untwisted baseline. 

The improved baseline can still be improved upon, especially through changes in sectional airfoil shape. The sensitivity of the drag and lift with respect to the airfoil can be visualized through a sensitivity contour plot shown below:

![[Screenshot 2026-01-23 at 8.10.34 PM.png]]
The regions with the higest gradient of $C_D$ are near the shock on the upper and lower surfaces. This indicates that shock reduction throigh local shape changes is the major drives in reducing $C_D$ at the beginning of the optimization. 

As for $C_L$, a high positive gradient is observed near the LE, indicating that moving in the positive y direction increases $C_L$. A high negative derivative is observed in the aft of the centerbody, indicating that moving the aft portion in the negative y direction increases $C_L$. 

In addition, the regions with high derivative values on the lower and upper surfaces are offset longitudinally, which suggest that airfoil camber on the centerbody can further increase $C_L$. 
