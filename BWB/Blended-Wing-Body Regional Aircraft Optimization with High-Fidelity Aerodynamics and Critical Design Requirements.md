This note is a summary of the paper by Gray and Zingg

## Introduction

Although airframe and propulsion technologies have continuously improved over time, a step change in the former is required to meet industry goals such as net-zero carbon emissions by 2050. 

The probability of reaching these goals is increased by pursuing research and development activities related to revolutionary rather than evolutionary designs such as the strut- or truss-braced wing, the blended-wing body or hybrid-wing body, the box wing, the double bubble, and the flying V. 

The BWB aircraft configuration was first conceptualized during the 1980s [[Some thoughts on  the design of Subsonic Transonic Aircraft for the 21st Century]], although the pure flying wing predates it by several decades. 

Research pertaining to the Boeing BWB-450 aircraft concept is summarized by Liebeck in a 2004 publication [[Liebeck BWB]], a 450-takeoff weight (MTOW) and 27% lower block fuel burn per seat mile than an equivalent configuration tube-and-wing (CTW) aircraft. 

The BWB configuration is inherently aerodynamically efficient mainly because it can ofer a high wetted aspect ratio (wingspan squared over wetted area) for a given internal volume, implying a high maximum $L/D$ ratio. 

Indeed, the surface area of a BWB aircraft is lowered by the absence of an empennage and the presence of a smooth blending segment between the centerbody and the wing, oreoever, the wingspan of a BWB aircraft can be made larger than that of an equivalently sized CTW aircraft without incurring a wing weight penalty because the thick, structurally efficient, and wide centerbody laterally offsets the wing root. 

Thus, the wingspan can be made high relative to the bending span if the practical wingspan limits imposed by airport gate sizes are circumvented through, foe example, folding wingtips. 

Further weight (induced drag) advantages are linked to the absence of an empennage, the ow maximum wing bending stress due to the similar spanwise distribution of weight and lifting loads and the partial transfer of lift onto the centerbody, and the low fuel weight due to low drag. 

The literature contains many studies of BWB aircraft that corroborate the discussed advantages: several are summarized by Bravo Mosquera et al. (add ref)

There remains a large variance in published block fuel burn predictions. Assuming optimization is sued to assess performance, this variance is due to differences in the objective function, the mission, the technology levels, the design requirements and other constraints, the considered aircraft design disciplines and model fidelity levels, and the type and quantitty of desiign variabels. 

A complete optimization problem formulation would optimize a weighted average objective function according accounting fot all flyable isions in industry relevant proportions, integrate the mist compatible current or future technologies, solve fully coupled high-fidelity models of every design requirement to aircraft design and certification and consider every relevant discipline, and include many design variables spanning all types. 

Clearly, the computational cost and complexity of such a problem formulation are intractable. 

One approach to reducing computational cost and complexity is mized-fidelity MDO, which is a hybrid approach that can combine low-fidelity conceptual-design equatuons with medium- to-high-fidelity physics-based models and consider only carefylly selected critical design requirements. 

The accuracy of a performance asesment based on mixed-fidelity MDO depends on several factors. Fundamental questions arising during the definition of such an optimization problem may include the following, with possible answers discussed in the specific context of BWB aircraft in this paper:

1) Which design requirements are mist critical to the accurate determination of the major design features and the accurate estimation of the performance metric ? 
2) Which aircraft design disciplines, for example, aerodynamics, structures, mass-property calculations, propulsion, and flight mechanics, are most critical to sufficient modle accuracy ? 
3) Which are the minimum-fidelity levels needed to construct accurate and efficient physics-based models of the performance metric and of each design requirement ?
4) Which design variabels and other constraints enable an optimizer to realize the potential of a given aircraft configuration without introducing unecessary manufacturing difficulties ir inhibiting the convergnece of the optimization problem ? 
5) Must all design variabels and relevant design requirements be cnsidered simultanously during optimization, or can simila conclusions be reached at a lower problem cost and comlexity through a sequential or decoupled treatment ? 

Numerical optimziation frameworks are particularly adept at designing the comlex multifunctional aerodynamic surfaces required for BWB aircraft; see for examle refs (add ref). 


The Ascent 1000 BWB designed by DZYNE Technologies, which is now being developed by jetZero, achoeves NASA's New Aviation Horizons Ultra-Efficient Subsonic transport strategic goals for reduced emisions, fuel burn, and noise levels at level N+2, and it has reached a relatively high technology readiness level. 

Moreoever, the benefit for a single-aisle-class aircraft is 55% when compared to the Boeing 737-800IWG. In the twin-aisle class, a NASA conceptual-level performance assessment estimated the block fuel burn benefit of a BWB aircraft comparable sized to a Boeing 777-200LR to be 54% on a seat-mile bais. 

A portion of the cited fuel-efficiency benefits are due to the efficient unconventional configuration alson, the rest is attributed to compatible future technoogies, some of which can be synergistic. 

Given the high degree of configuration integration characteristic of BWB aircraft, accurate performance assessments typically consider stability and control constraints in addition to necessary lift and pitch trim constraints. 

Lyu and Martins imposed constraints on trim and center of gravity location in a sinle-point twist and section-shape optimization of the Boeing BWB-450 based on RANS equations showing a 0.36% increase in trimmed cruise drag per unit percent MAC increase in the static margin near neutral stabilityl a negative static margin typically makes BWB aircraft more efficient due to ower trim drag (add ref)

The short-coupled nature of BWB pitch control surfaces can imply high overall design sensitivity to low speed trim and controllability.  Accordinly, considerable work has been done to study this aspect of their design. Meheut et al performed aerodynamic shape optimization of the AVECA BWB aircraft while enformcing cruise trim constraints and ensuring that rotation is achoevale through a low speed pitching moment constraint. 

Reist and Zingg studies the impact of allowing a negative cruise static margin to increase the fuel efficiency of a regional-class BWB aircraft. 

Reist et al. studies the influence of several simultanesouly enforced SC requirements on the optimal shape and performance of regional-class BWB aircraft. 

The aircraft was trimmed, and its static margin was limited at cruise directional trim was achived on the ground under inoperative conditions using fin-or winglet-mounted rudders, and nearly-full-span pitch control surfaces. 

All constraints were satisfied, but the rotationa constraint led to 8.4 and 4.2% penalties in block fuel burn and MTOW, respectiely, and the optimzied designs were highly unstable at low speeds. 

The requirement of directional control authority at low speed was found to be particulalry challenging for the X-48B BWB aircraft despite its use of both winglet-mounted rudders and outboard split elevons. (add ref)

Cook and de Castro (add ref) studied the static and dynamic SC characteristics of a alrge BW aircraft. The limited static margin range in which longitudinal trim could be achieved at low speed was highlighted. 

Garmendia et al (add ref) concluded that sing three elevons of unequal span fractions per wing leads to a reduction in control system weight and power usage and a small block fuel burn benefir over configurations with a larger number of elevons, with superior configurations having one longer outboard elevon and two shorte inboard elevons. 

## Current study

Despite ample interest in the BWB concept only a small proportion of projects have focused on regional- or single-aisle class airlines. There has been some doubt that the BWB configuration is significantly advantageous in the smaller aircraft classes. 

## Objective Function and Mission

Chau and Zingg and Zingg et al. minimized block fuel burn in RANS-based comparitive studies oof unconventional and CTW aircraft. 

An example of a performance metric biased toward profitability is direct operating costs, and one biased farther toward environmental performance is climate change impact. 

Block fuel burn is an important part of both metrics, but the latter has very high modeling error and strong dependence on highly variable mission parameters such as cloud cover. Therefore, design-mission block fuel burn is selected as a performance metric in this work. 

A maximum payload and a maximum range mission define the MTOW-limited portion of a classical payload-range diagram used for transport aircraft sizing.  The MTOW-limited design mission with a full passenger payload lies somewhere between these two points. It is used for performance analysis and sizing in this work becasue the main goals are not dependent on matching the exact capabilities of a reference aircraft. 

The design mission of the Embraer E190-E2 best-in-class regional jet is used as a reference. It consists of flying 104 passengers a distance of 3100 n miles with an initial cruise altitude of 36,000 ft and a Mach number of 0.78. 

Diverseion and loiter mission segments consist of flying an additional 100 n miles and loitering for 45 mins, both at an altitude of 15,000 ft and a Mach number of 0.50; design-mission cruise data are reused to simplyfy this calculation. 

BWB aircraft typically reach an optimal balance between zero-lift drag and lift-dependent drag at higher cruise altitudes than CTW aircraft due to lower wing loading (add ref). However, nitrogen oxides and the weight of the noncylindrical pressure vessel gets increasingly high and uncertain. 

## Technology Levels

A BWB aircraft is several years away from being built so it can be tempting to outfit the aircraft with compatible future technologies to to assess its potential. 

For example, low-nitrogen-oxide combustors could open the possibility f increasing cruise altitudes and this BWB fuel efficiency while keeping climate change impact low. 

Sustainable fuels such as hydrogen are compatible with the often larger internal volume of a BWB aircraft [[Aerodynamic Shape optimization of a Liquid Hydrogen Powered Blended Wing Body configuration]].  PRSEUS technology could enable a low-weight noncylindrical pressure vessel and boundary-layer-ingesting engines and distributed propulsors can ingest a significant portion of the centerbody layer. 

However, including sch models in the optimization would require significnant speculation that degrades the credibility of the output blok fuel bur estimate. 

Thus, current materials are assumed for the airframe, the engines are modeled after the existing Pratt & Whitney PW191G engine, folding wing tips can be used, kerosene-based jet fuel is sued, and full turbulent flow is assumed. 

## Design Requirements and Analysis Points

The design requirements are summarized below:

1) Start of cruise trim: The sums of vertical forces and of pitching moments must both vanish while considering aerodynamics, thrust, and weight, but no control surface deflections. 
2) Top of climb rate of climb: The excess thrust at the top of climb must give a rate of climb of at least 300 ft/min
3) OEI-VMCG directional trim: The rudders must be able to trim the unbalanced thrust at 97.2 kt VmCG
4) Takeoff rotation capability: When variable length landing gear is not used, an initial pitch acceleration of 3 deg/s^2 must be produced by deflecting the pitch control surfaces at VR
5) Takeoff field length: A TOFL of at most 5410 ft is imposed while considering accelerate-stop and accelerate-go conditions under both AEO and OEI conditions. 
6) Critical steady cimb flight path angle: AN OEI steady flight path gradient of 2.4% must be achievable after liftoff. 
7) Safety margin to stall speed: $V_{LOF_{AEO}}$ , $V_{LOF_{OEI}}$ , $V_{SC_{AEO}}$  and $V_{SC_{OEI}}$  must exceed 1.13 $V_s$
8) Engine failure response: There must be a two second margin between $V_{EF}$ and $V_1$.
9) Rotation speed: $V_R$ must exceed $V_1$. 
10) Critical low speed trim: The sums of vertical forces and of pitching moments must both vanish while considering aerodynamics, thrust, and weight during a 132kt approach; flap elevon deflections are allowed but no slats are considered in this work. 
11) Critical low-speed static margin: A relaxed static margin of -4% $MAC_0$ is imposed under critical CG (aftmost) , weight (MTOW; conservatively), and thus (zero) conditions during a 132-kt approach. 
12) The flight -deck and cabin must reside within the centerbody, and the cargo hold must reside withn the centerbody and or blending segment. 
13) Wing volume: 57.6% of the wing volume less a 5-ft wingtip margin must exceed the fuel volume. 
14) Centerbody rounded nose: For flight-deck positioning and transonic shock and separation mitigation during a sidseslip, the initial rounded centerbody nose shape must be maintaned through interpolating the centerbody chord perturbations and limiting the foremist top and bottom section-shape design variables to 80% of their iniitial value. 




these design requirements are assumed critical to the determination of the primary design features and the accurate calculation of the design-mission block fuel burn. 

Thus, aircraft must be analyzed at
1) the start of cruise, 
2) on the ground at the minimum control speed $V_{MC_{G}}$ and 
3) in the low speed-flight at sea level outside of ground effect. 


## Cruise Design requirements

The aircraft lift and pitching moment must be trimmed at the start-of cruise analysis point, whose conditions are described earlier, with corresponding weight, CG and thrust. The pitch control surfaces are not free to help trim the aircraft, and top-of-climb rate of climb, which must exceed 300 ft/ min is calculated based on daa from thiis analysis point. The cruise static margin is not constrained becasue the low-speed equivalent is critical. 

## Low-Speed-Flight Design Requirements

The static margin of the trimmed aircraft is calculated as described in the papers Section II D.3, and it must be kept above -4% $MAC_0$ under the tested critical conditions of 
	1) The aftmost CG
	2) The heaviest weight MTOW
	3) The lowest reasonable speed (132 kt which approximates 1.13 times $V_s$)
	4) and zero thrust. 

The first condition reduces the aircraft stability directly

The second and third induce a high angle of attack and thus a high nose-up pitcing moment given that the aircraft is statically unstable

the fourth induces downward pitch contril surface deflections for these control surfaces that are positioned on wing segments with a center of pressure lying begind the C.G. 

As discussed in the paper, section iV B.4, downward contrl surface deflections cause a significant forward movement of the local aerodynamic center, thus destabilizing the aircraft. Indded, the benchmark optimized aircraft is allowed to be slightly statically unstable to improve performance. -> Implicit in this is assumption is the certifiability of stability augmentation software before BWB aircraft enter the market. 

Section V in the paper discusses the implications of requiring a positive static margin. 

## Design variables and Other constraints

The following table summarizes the design variables:

1) Angle of attack: Cruise 1, OEI 0, Low Speed 1, Rotation 0; Bounds Cruise deck angle between 0 and 3 degrees
2) Elevator deflection: Cruise 0, OEI 0, Low speed 1, Rotation 1; Bounds $\pm 20.0^o$
3) Flap-elevon deflaction: Cruise 0, OEI 0, Low speed 3, Rotation 3; Bounds $\pm 12.5 ^0$
4) Rudder deflection: Cruise 0; OEI 1, Low speed 0, Rotation 0; Bounds $\pm 30.0^0$ 
5) Twist angle 11
6) Cross-section shape: 220
7) Chord length: 5
8) Segment span including winglet height: 4
9) Segment sweep: 4
10) Wing dihedral: 1
11) Interior polyhedron perturbation: 3
12) OEW CG perturbation: 1
13) Takeoff field length variables: 6
14) Engine scaling 1
15) Thrust line angle: 1; Bounds $\pm 2^o$ 

In addition to the OML design variables, other design variables exist that influence an aspect of the designs. 

The angle of attack is free at cruise and at the low speed flight analysis point, where the pitch control surfaces are free. 

They are also free at the takeoff rotation analysis point, and the rudders are free at the OEI-$V_{MC_G}$ analysis point.

Six design variables help satisfy the takeoff and initial climb constraintsl there are $V_{EF}$, $V_R$, $V_{{LOF}_{AEO}}$ , $V_{{LOF}_{OEI}}$ ,a dn the airborne times requird to reach the 35 ft takeoff screen height under AEO and OEI conditions. 



## Optimization Problem Solution Strategy

The multistage strategy is shown algorithmically in the figure below:

![[Screenshot 2026-01-21 at 9.49.45 PM.png]]and is used to solve the moxed-fidelity MDO problem efficientyl and effectively through grid sequencing and parameter estimation. 

The optimization is initially undertaken on the coarse $L_0$ grids with respect to the twist, cross-section-shape, and some non-geometric design variables (interior polyhedron perturbation, OEW CG perturbation and thrust line angle), and all cruise trim and sizing constraints are enforced except the wingtip ground-strike constraint. 

Once an optimal solution is found, the discretization-error correction factors are computed, and the optimization is warm started on the $L_2$ grid with all design variables and constraints. 

The other fixed parameters discussed in the following are then recomputed on the same grid. After convergence, the discretization error correction factors are recomputed. 

The cruise grid is then refined oe last time to the $L_4$ level, the $L_3$ grid is used for the low-speed-flight analysis point, and the $L_2$ grid is resued for the $OEI-V_{MC_G}$ and rotation (when considered) analysis points. 

Flow solution results thus correspond with the desired constraint evaluation accuracy; namely, the finest grid used for cruise performance analysis increases the accuracy of the calculation of the relatice contributions of the zero-lift and lift-dependent drag. 

Select parameters are treated as fixed during optimization and updated between warm-starts as more information on the optimal design becomes available. Namely, the takeoff constraints are not sufficiently sensitive to the costly-to-compute liftoff angle of attack, zero-lift drag coefficient and induced drag-factor $1/\pieAR$ to justify updating these quantities during optimization. 

The maximum lift coefficient used is based on a fine-grid estimate produed using the pitch control surface deflections found to be optimal at the low-speed-flight analysis point. 

As shown in the figure, the longitudinal and vertical position of the engines is teated as fixed during optimization to avoid the problem exploitation. 

