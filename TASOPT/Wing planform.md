
The surface geometry relations derived below correspond to the wing. Mose of these apply equally to the tails if the wing paramters are simply replaced with the tail counterparts. 

## Chord distribution

The wing or tail surface is assumed to have a two-piece linear planform with constant sweep $\Lambda$. The inner and outer surface planforms are defined in terms of the center chord $c_0$ and the inner and outer taper ratios

$$ \lambda_s = c_s/c_0$$
$$\lambda_t = c_t/c_0$$
Similarly, the spanwise dimensions are defined in terms of the span b and the normalized spanwise corrdinate $\eta$. 

$$ \eta = 2y/b $$
$$ \eta_0 = b_o0/b  $$
$$ \eta_s = b_s/b$$
For generality, the wing center box width $v_0$ is assumed to be different from. the fuselage width to allow possible strongly non-circular fuselage corss-sections. it will also be different for the tail surfaces. A planform break inner span $b_s$ is defined where possible also a strut or engine is attached. 

$$
\frac{c(\eta)}{c_0} =
\begin{cases}
1, & 0 < \eta < \eta_o \\[6pt]
1 + (\lambda_s - 1)\dfrac{\eta - \eta_o}{\eta_s - \eta_o}, & \eta_o < \eta < \eta_s \\[6pt]
\lambda_s + (\lambda_t - \lambda_s)\dfrac{\eta - \eta_s}{1 - \eta_s}, & \eta_s < \eta < 1
\end{cases}
$$

## Surface area and aspect ratio

The surface area $S$ is defined as the exposed surface area plus the fuselage carryover area

$$ S = \int_{0}^{b/2} cdy = c_0b K_c $$

where $K_c$ is expressed as

$$ K_c = \int_{0}^{1} C d \eta  = \eta_0 + \frac{1}{2}(1 + \lambda_s) (\eta_s - \eta_0) + \frac{1}{2}(\lambda_s + \lambda_t) (1 - \eta_s)$$

With surface the surface area defined, the aspect ratio is expressed as:

$$AR = \frac{b^2}{S}$$
It is alose useful to define the wing's mean aerodynamic chord $c_{ma}$ and area-centroid offset $\Delta x_{wing}$ from the center axis

$$\frac{c_{ma}}{c_0} = \frac{2}{S} \int_{0}^{b/2} c^2 dy$$
$$ \Delta x_{wing} = \frac{2}{S} \int_{b_02}^{b/2} c(y - y_0) tan \Lambda dy$$

with $$ x_{wing} = w_{wbox} + \Delta x_{wing}$$
The wing area centroid is used in the fuselage bending load calculations. 

## Reference quantities

The aircraft reference quantities are chosen to be simply the values for the wing

$$ b_{ref} = (b)_{wing}$$
$$ S_{ref} = (S)_{wing}$$
$$AR_{ref} = (AR)_{wing}$$
For normalizing pitching moments, the mean aerodynamic chord is traditionally used. 