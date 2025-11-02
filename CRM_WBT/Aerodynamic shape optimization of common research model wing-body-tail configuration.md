The wing and horizontal tail play key roles in the aerodynamic performance of conventional aircraft configurations, since thay directly affect the lift, drag, and moment of the aircraft. Since the benefit of drag reduction by optimizing the wing alone might not be realized once the full aircraft configurations is trimmed (i.e, when the aircraft is in equilibrium with respect to forces and moments), it is important to consider the trim constraint when performing the optimization. In typical transonic aircraft, trim is achieved by rotating the whole horizontal tail. This trim can be enforved without modeling the tail by constraining the moment of the wing alone, as noted by Lyu et al 2015 and Ranjan et al 2025. 

Although this prevents the wing from producing too much of a pitch down moment, limiting the trim drag, it does not allow for a tradeoff between wing aerodynamic performance and the trimming of the full aircraft. 

In addition, the aerodynamic load on the tail influences the circulation distribution of the whole aircraft in the Trefftz plane, directly influencing the induced drag (see [[Kroo 1983]])

Moreover, the minimum induced drag for a given wing-tail system is not achieved with an elliptically loaded wing since the optimal wing shape and twist are influence by the horizontal tail design, so it is important to consider the whole system. 

To address this need, we perform a series of aerodynamic shape optimizations of the Common Research Model configuration.  The investigations in this paper aims to answer several questions related to the trim f full configurations:
1. First we explore the differences in the results obtained by optimizing the aircraft with and without trim constraints and with and without horizontal-tail shape design. 
2. Second, we investigate how close we can get to the true optimum by optimizing the full configuration with the shaping of the wing in the presence of the body only and by incorporating a trim penalty based on a value from a trimmed drag polar of the whole configuration. 

In this paper, we present the results of the lift-constrained drag minimization of the CRM wing-body-tail configurations using RANS-CFD, with shape optimization of both the wing and tail simultaneously. 

Aerodynamic shape optimization with gradient-based optimizers has been extensively investigated in the last few decades (see Reuther et a. 1999, Nielsen and Anderson 1999, Bueno-Orovio et al 2012, Hicken and Zingg 2010, Vassberg and Jameson 2014, Telidetzki et al 2014, Carrier et al 2014, Lyu et al 2015, Lyu and Martins 2014. )

Several researchers have investigated a RANS-based single point benchmark developed by the AIAA Aircraft Design Optimization Discussion Group, which consists of shape optimization of the CRM wing alone (Lyu et al 2015, Vassberg and Jameson 2014, Telidetzki et al 2014, Carrier et al 2014), but trim considerations for all studies were limited to a pitch moment coefficient constraint. 

A few studies have considered the trimmed CRM configuration in the context of aerostructrual design optimization, in which both the aerodynamic shape and structural sizing are optimized (Liem at al 2015, Kenway and Martins 2014). 

For tail design optimization, several investigations hhave addressed conceptual-level design, such as the tail sizing, dihedral, and load (Kroo 1983, Laitone 1978, Phillips et al 2006), but few studies have considered the trim ([[Kenway and Martins 2014]], [[Cliff et al 2001]]). 

The motivation for the present work is that there is currently no thorough study of full configuration using RANS-based aerodynamic shape optimization using the tail rotation to trim the aircraft and the influence of the trim constraint on the design. 

In this paper, we choose the [[4th Drag Prediction Workshop]] CRM wing-body-tail configurations as our baseline model. The reason for choosing this configurations is that the DPW-4 CRM is representative of a conventional wide-body commercial transport aircraft, which includes a supercritical wing, a wing-body fairing, and a horizontal tail (Vassberg et al 2008). The horizontal tail was designed to satisfy typical stability and control requirements (Vassberg et al 2008), so the DPW-4 CRM is suitable for this investigation. 

## Baseline geometry

The baseline geometry is the wing-body-tail configuration with the tail rotation set to zero. 

The reference point is at the 20% mean aerodynamic chord, which corresponds to the position of the center of gravity. The coordinates for this point are (x,y,z) = (33.677, 0.0077, 4.520) meters. The reference area is 383.69 $m^2$, and the reference length is 7.005 $m$. The nominal flight condition of the CRM is a cruise Mach number of 0.85, with a nominal lift coefficient of $C_L$: 0.50.  The Reynolds number is selected as 5 million based on the mean aerodynaic chord, which is consistent with the wind tunnel test. 


