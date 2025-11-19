## Abstract

The blended wing body is an aircraft configuration that has the potential to be more efficient than conventional large transport aircraft configurations with the same capability. However, the design of the blended wing is challenging due to the tight coupling between the aerodynamic performance, trim, and stability. 

A total of 273 design variables: twist, airfoil shape, sweep, chord and span, are considered. The $C_D$ at the cruise condition is minimized subject to lift, trim, static margin and center plane bending moment constraints. 

The study investigates the impact of the various constraints and design variables on optimized blended-wing-body configurations. The lowest drag among the trimmed and stable configurations is obtained by enforcing a 1\% static margin constraint, resulting in a nearly elliptical spanwise lift distribution. Trim and static stability are investigated at both on- and off-design flight conditions. The single-point designs are relatively robust to the flight conditions, but further robustness is achieved through a multipoint optimization. 

## Introduction

One of the most promising ways to reduce fuel burn is to use an unconventional aircraft configuration. Unconventional aircraft configurations, such as the blended wing body, have the potential to significantly reduce the emissions and noise of future large transport aircraft [[Liebeck BWB]]. 

The BWB configuration, also known as the hybrid wing body, is characterized by an airfoil-shaped center-body that integrates payload, propulsion, and control surfaces. Compared to the classic tube-and-wing configuration, the BWB has superior aerodynamic performance (add ref):

	1) The reduction in wetted area substantially reduces the skin friction drag
	2) All lifting design reduces the wing loading and improves the spanwise lift distribution
	3) Smooth blended wing centerbody intersection reduces the interfeence drag
	4) Area rule shape of the BWB reduces the wave drag at high transonic speed. 

The center-body provides a substantial portion of the total lift, thus reducing the wing loading. The low wing loading ensures excellent low-speed characteristics as well, making heavy high-lift mechanism, such as the double-slotted flaps, redundant. 

The cross-sectional area of the BWB is similar to that of the Sears-Haack body, which results in lower wave drag at transonic speeds, according to Whitcomob's area rule (add ref). 

However, the design of BWB configurations introduces new challenges:

	1.) The main problem is that, because the BWB does not have a horizontal tail, the pressure distributions over the centerbody and wings must be carefully designed to maintain trim and the desired static margin. 
	
	2.) The thick arifoil shape of the centerbody also makes it a challenge for the BWB to achieve low drag wile generating sufficient lift at a reasonable deck angle.

Thus, there are critical tradeoffs between aerodynamic performance, trim and stability. 

Several authors have investigated the design optimization of the BWB configuration. Liebeck (add ref) and Wakayama (add ref) presented the MDO of the Boeing BWB 450. They used a lattice model and monocoque beam analysis, and they also considered the trim stability of the BWB. 

Qin et al (add ref) performed an aerodynamic optimization of the European MDO BWB (MOB) geometry, including inverse design and 3D shape optimization with a trim constraint. They optimized the design in three dimensions using an Euler =-based computational fluid dynamics. 

Peigin and Epstein (add ref 9) used a genetic algorithm and reduced-order methods to perform a multipoint drag optimization of the BWB with 93 design variables. They used a full Navier -Stokes analysis with reduced-order methods. 

Kuntawale (add ref) and Kuntawale at al (add ref) studied BWB planform and shape drag minimization using Euler CFD with an adjoint implementation. 

Mehut at al ( add ref) performed a shape optimization of AVECA flying wing planform subject to a low speed takeoff rotational constraint. They optimized a total of 151 design variables, and they used CFD with a frozen turbulence RANS adjoint to compute the gradient. 

Mader and Martins (add ref) studied the Euler-based shape optimization of a flying wing considering trim, bending moment constraints, and both static and dynamic stability constraints. Using a minimum induced drag planform as a reference, they studied the effect of the various constrains on the optimal designs.

Their results showed that, at subsonic and moderate transonic speeds, the static constraints can be satisfied with airfoil shape variables alone using a reflex airfoil. However, at high transonic speeds, or when considering dynamic stability constraints, the optimal designs required sweep, twist, and airfoil shape variables to minimize the drag while satisfying the constraints. 

Lyu and Martins ( add ref) investigated the BWB shape optimization with bending moment, trim and static margin constraints using Euler CFD, including planform optimization. 

They followed this with a similar study that used a RANS solver, which provided the basis for the present study. 

Reist and Zingg (add ref) studied the aerodynamic shape optimization of a short range regional BWB with Euler CFD. 

What is missing is a comprehensive and systematic study of a BWB configuration that investigates the design trade-offs between aerodynamic performance, trim, stability, as well as structural considerations, with appropriate fidelity. 

In this case, the appropriate fidelity is RANS CFD: whereas Euler-based optimization can provide design insights, the resulting optimal shapes are significantly different from those obtained with RANS, and Euler-optimized shapes tend to exhibit non-physical features such as sharp pressure recovery near the trailing edge. 


We explore the effect of trim constraint, bending moment constraint, required static margin, and center of gravity location on the BWB optimal shape. We also investigate the impact of multipoint design optimization. 

## Conclusions

A series of RANS-based aerodynamic shape optimization study of a BWB configuration was presented to understand the tradeoffs between aerodynamic performance, and constraints on trim, stability, and bending moment. 

These studies also explored the effect of considering different sets of aerodynamic shape design variables (twist, airfoil shape, and planform shape) in the design optimization. 

The BWB configurations obtained in studies 0 and 1 had the lowest drag coefficient, but they are impractical because they are not trimmed. The airfoil design variables proved essential to the reduction of the shock on the upper surface and the wave drag associated with it.

The enforcement of the trim constraint in study 2 caused a 5.6% increase in $C_D$. By moving the CG aft from 40% MAC to 50% MAC, this drag penalty was reduced to 2.3%, but resulted in a negative static margin (-1.8 %)

Study 3 provides the best compromise between performance and stability by enforcing a small static margin that can be tolerated in a commercial airplane (1%) and including the CG position as a design variable. This resulted in a trimmed configuration that exhibits nearly elliptical lift distribution and the lowest drag among the trimmed stable designs. This was achieved by a combination of washout and reflex airfoils determined by the optimizer to be the best. 

The optimized BWB at off-design flight conditions was also investigated by analyzing it for a range of Mach numbers while enforcing trim. The optimized design exhibited significantly lower drag over the entire transonic regime when compared to the baseline. In the optimized design, a low trim drag at high speeds ad a high trim drag at low speeds was observed, which was the opposite of the baseline BWB trend. 

In study 5, the design space was further explored by adding wing planform design variables to the optimization while enforcing a center plane bending moment constraint. The addition of planform variables increased the span by 3% and reduced the sweep angle by 4 degrees. This demonstrated the benefit of simultaneously optimizing the planform and shape, and highlighted the importance of aero-structural considerations. 

One of these considerations is the structural weight increase incurred by increases in span or sweep, which were addressed by enforcing the bending moment constraint. 

Th results showed that, when the bending moment constraint was reduced to 60% of the baseline value, the optimal design exhibited negative loading at the wing tips. 

Finally, the effect of multipoint optimization was studied in the Study 6. The contours of $ML/D$ for the twist-optimized baseline, single point optimum and multipoint optimum were also compared. These contours showed that the maximum $ML/D$ occurs at a lower cruise Mach number and higher $C_L$ than the design flight conditions, indicating that the configuration should either fly higher or have a smaller planform area. Nevertheless, the aerodynamic shape optimization successfully moved the $ML/D$ peak toward the design points, and flattened the peak in the multipoint case. 

In the case of the BWB in particular, the optimal combination of the wing twist, and airfoil reflect to obtain the lowest drag while satisfying trim, stability and structural constraints is not obvious, but numerical optimization can help designers find the best possible configuration. 










