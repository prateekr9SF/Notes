## Lift distribution

The surface lift distribution $\tilde{p}$ is defined in terms of a baseline piecewise-linear distribution $p(\eta)$ defined like the chord planform, but with its own taper ratios $\gamma_s$ and $\gamma_t$. These are  defined using local sectional $c_l$ factors $r_{c_{ls}}$ and $r_{c_{lt}}$

$$ \gamma_s = r_{c_{ls}} \gamma_s$$

$$ \gamma_t = r_{c_{lt}} \gamma_t$$

$$
\frac{p(\eta)}{p_o} \equiv P(\eta; \eta_o, \eta_s, \gamma_s, \gamma_t) =
\begin{cases}
1, & 0 < \eta < \eta_o \\[6pt]
1 + (\gamma_s - 1)\dfrac{\eta - \eta_o}{\eta_s - \eta_o}, & \eta_o < \eta < \eta_s \\[6pt]
\gamma_s + (\gamma_t - \gamma_s)\dfrac{\eta - \eta_s}{1 - \eta_s}, & \eta_s < \eta < 1
\end{cases}
$$


To get the actual aerodynamic load $\tilde{p}$ , lift corrections $\Delta L_0 $ and $\Delta L_t$ are applied to account for the fuselage carryover and tip lift rolloff. The detailed shapes of these modifications are not specified, but instead only their integrated loads are defined by the following integral relation:
$$ \frac{L_{wing}}{2} = \int_{0}^{b/2} \tilde{p} dy = \Delta L_0 + \Delta l_t$$

The corrections are specified in terms of the center load magnitude $p_0$ and the $f_{L_0}$, $f_{L_t}$ adjustment factors

$$ \Delta L_0 = f_{L_0} p_0 \frac{b_0}{2} = f_{L_0}p_0 \frac{b}{2}\eta_0$$
$$ \Delta L_t = f_{L_t}p_t c_t = f_{L_t} p_0 c_0 \gamma_t \lambda_t $$
with $f_{L_0} \approx -0.5$ and   $f_{L_t} \approx -0.05$

## Lift load magnitude (Wing only)

The wing's $p_0$ center loading magnitude is determined by requiring that aerodynamic loading integrated over the whole span is equal to the total weight times the load factor minus the tail lift.

$$ 2 \int_{0}^{b/2} \tilde{p}(\eta) dy = p_0 b \int_{0}^1 P(\eta) d\eta + 2\Delta L_0 + 2 \Delta L_t  = NW - (L_{htail)_N} $$
For structrual sizing calculations $N =N_{lift}$ is chosen, and the apporpiate value of $(L_{htail})_N$ is the worst case (most negative) tail lift expected in the critical sizing case. Once possible choice is the trimmed tail load at dive speed, where $N_{lift}$ is most likely to occur. 

The wing area and aspect ration definitions allow the root chord and tip lift drop to be expressed as

$$ c_0 = b K_0$$
$$ \Delta L_t = f_{L_t} p_0 b K_0 \gamma_t \lambda_t$$
where $$K_0 = \frac{1}{K_c AR}$$
so that $$ 2 \int_{0}^{b/2} \tilde{p}(\eta) dy = p_0 b \int_{0}^1 P(\eta) d\eta + 2\Delta L_0 + 2 \Delta L_t  = NW - (L_{htail)_N} $$
can be evaluated to the following. 

The $P(\eta)$ integrals have the form as for $C(\eta)$ :

$$ p_0 b K_p = NW - (L_{htail})_N$$
where $$K_p = \eta_0 + \frac{1}{2} (1 + \gamma_s) (\eta_s - \eta_0) + \frac{1}{2} (\gamma_s + \gamma_t)(1-\eta_s) + f_{L_0}\eta_0 + 2 f_{L_t} K_0 \gamma_t \lambda_t $$

The root and planform-beeak loadinfs can then be explicitly determiend as

$$ p_0 = \frac{NW - (L_{htail})_N}{K_pb}$$

$$p_s = p_0 \gamma_s$$
$$ p_t = p_0 \gamma_t$$


