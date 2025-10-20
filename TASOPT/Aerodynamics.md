## Wing profile drag

The power dissipated  in the wing's surface and wake for the non-ingesting case defiens the wing's profile drag coefficient as:

$$
C_{D_{wing}} = \frac{\Phi_{surf} + \Phi_{wake}}{\frac{1}{2}\rho V_{\infty}^3 S}
$$

The actual calculation of $C_{D_{wing}}$ is via the drag using infinite swept wing theory, which also gives the lift in terms of the perpendicular-plane velocity $V_{\bot}$ and $c_{l_{\bot}}$. The figure below shows these relations:

![[Screenshot 2025-10-20 at 2.26.42 PM.png]]


These relations are related to the local loading via

$$V_{\bot} = V_{\infty} cos \Lambda$$
$$dL = \tilde{p} dy = \frac{1}{2}\rho V_{\bot}^2 c_{\bot} cl_{\bot} dy_{\bot}$$
$$ p_0 P(\eta) = \frac{1}{2}\rho V_{\infty}^2c_0 C(\eta) cl_{\bot}(\eta) cos^2 \Lambda$$
excluding the wing center and extreme tip where the lift adjustments $\Delta L_0$ and $\Delta L_t$ are located. The wing loading scale $p_0$, as described in [[Surface Airloads]] in level flight is obtained from $$ p_0 = \frac{NW - {L_{{htail}_N}}}{K_pb}$$
with N = 1. Here  $K_p$ is defined as TBD. 

Using the above definition of the lift loading magnitude, we substitute in 

$$ p_0 P(\eta) = \frac{1}{2}\rho V_{\infty}^2c_0 C(\eta) cl_{\bot}(\eta) cos^2 \Lambda$$
to get an explicit expression for the local lift coefficient as

$$ c_{l_{\bot}} = \frac{C_L - C_{L_{htail}}} {cos^2 \Lambda} \frac{S}{K_pbc_0} \frac{P(\eta)}{C(\eta)}$$

using this $c_{l_{\bot}}$ and alose $M_{\bot}$ , the perpendicular-plane friction and pressure drag coefficients are then obtained from a 2D airfoil drag database having the form 

$$C_{d_{f}} = f_{wexcr} \overline{c_{df}}(c_{{l_\bot}}, M_{\bot}, \frac{t}{c}) \bigg( \frac{Re_c}{Re_{ref}} \bigg)^{a_{Re}} $$
$$C_{d_{p}} = f_{wexcr} \overline{c_{dp}}(c_{{l_\bot}}, M_{\bot}, \frac{t}{c}) \bigg( \frac{Re_c}{Re_{ref}} \bigg)^{a_{Re}} $$
where $$M_{\bot} = M_{\infty}cos \Lambda$$
$$\frac{t}{c} = \overline{h}$$
$$Re_c = \frac{\rho_{\infty}V_{\infty}c}{\mu_{\infty}}$$
$$a \sim -0.15$$
and $f_{wexcr} \geq1$ is an empirical specified factor to account for wing excrescence drag sources, and $Re_{ref}$ is a reference Reynolds number at which the database functions $\overline{c_{d_f}}$ , $\overline{c_{d_p}}$, were computed. The chord Reynolds number $Re_c$ could of course be treated as an additional parameter in the database, but a considerable increase in the size of the database and computational effort needed to construct it. The value of the Re-scaling exponent $a_{re} \sim -0.15$  is appropriate for fully-turbulent flow. 

Note that the database includes the airfoil thickness/chord ratio, which is crucial for obtaining a realistic wing thickness/sweep/$C_L$/Mach tradeoff. The thickness dependence is determined by viscous MSES calculations on a number of transonic airfoils or varying thickness. Each airfoil has been designed independently for a well-behaved transonic drag rise, so that the database returns $c_{df}$ and $c_{dp}$ values representative of the best airfoil technology. 

A piecewise linear airfoil thickness distribution is assumed, defined by the three values $\overline{h_0}$, $\overline{h}_s$ and $\overline{h}_t$.

$$
\bar{h}(\eta) =
\begin{cases}
\bar{h}_o, & 0 < \eta < \eta_o \\[6pt]
\bar{h}_o + (\bar{h}_s - \bar{h}_o)\dfrac{\eta - \eta_o}{\eta_s - \eta_o}, & \eta_o < \eta < \eta_s \\[6pt]
\bar{h}_s + (\bar{h}_t - \bar{h}_s)\dfrac{\eta - \eta_s}{1 - \eta_s}, & \eta_s < \eta < 1
\end{cases}
$$


On a typical transport wings, most the thickness/chord variation occurs inboard, so in that case, only $\overline{h}_0$ ad $\overline{h}_s$ would be considered as design variables, and $\overline{h}_t$ = $\overline{h}_s$ would be assumed. 


The 2D profile drag coefficients are applied to the swept wing using infinite swept-wing theory. This treatment is exact for laminar flow on untapered wings, and quite accurate for turbulent flow. 

	The friction drag is assumed to scale with the freestream dynamic pressure and to act mistly along the freestream flow direction
	
	 The pressure drag from the shock and viscous displacement is assumed to scale with the wing-normal dynamic pressure and to act normal to the wing-spanwise axis.
	 
The total local streamwise drag element is then given as 

$$ dD_{wing} = dD_f + dD_p = dD_f + dD_{p_{\bot}}cos \Lambda$$

$$dD_{wing} = \frac{1}{2} \rho V_{\infty}^2 cc_d dy $$
$$c_d = c_{d_f} + c_{d_p} cos^3 \Lambda$$ 
However, this relation is not realistic near the fusealge. Here, the potential flow is forced parallel to the freestea direction which causes the wing shock to become locally unswept. Also, the full streamwise dynamic pressure (as opposed to the wing-normal dynamic pressure) actrs at the trailing edge where most of the displacement effect pressure drag occues. Hence, the sweep correction is dropped off towards the fusealge via the heuristic "unsweep" function $f_{suns}(\eta)$ 

$$f_{Suns}(\eta) = \bigg ( -\frac{1}{k_{Suns}} \frac{\eta - \eta_0}{C(\eta)} \frac{b}{2c_0}\bigg )$$
where $K_{Suns} \approx 0.5$. This decay constant controls the area of the wing most influenced by the shock unsweep correction. 

The overall wing profile drag is then obtained by numerical integration 

$$ C_{D_{wing}} = \frac{D_{wing}}{\frac{1}{2}\rho V_{\infty}^2 S} = \frac{bc_0}{S} \int_{\eta_0}^{1} c_{d}(\eta) C(\eta) d\eta $$

