
### Abstract

This paper explains why a spark ignited gasoline engine, intake pressurized with three cascaded stages of turbocharging, was selected to power NASA's contemplated next generation of high altitude atmospheric science aircraft. 

The paper presents the two available options (the turbojet and the turbocharged spark ignited engine) which are discussed and compared in the context of the flight regime. 

We show that for  the unique nature of the sampling mission, coupled with the economic considerations pursuant to aero engine development, point to the spark ignited engine as the only cost effective solution available. 

Surprisingly, this solution compares favorably with the turbojet in the flight regime of interest. 

### Introduction

The in situ measurements are hardest to obtain since they involve physical samples taken by airborne instruments. Aircraft are the preferred instrument platform because of the length and directness of the flightpath, which allows large number of samples to be obtained at specified locations in the atmosphere, at the specific times dictated by science opportunity. 

There are a limited number of supersonic aircraft capable of flying over 80 kft, but these aircraft achieve high altitude by flying supersonically. The aerodynamic heating and shock associated with supersonic flight cause changes to the air sample which negate the measurements being made. 

The airplane which performs the sampling mission must be subsonic. This presents a contradiction - the most straight-forward way to achieve high altitudes is to fly fast, but this airplane must fly high and slow-a very difficult thing to achieve. 
### The Propulsion challenge

It is widely acknowledged that the propulsion system is the most difficult technical challenge.  Whether it is manned or unmanned, an aircraft designed to fly subsonically > FL800 for > 4 hours will require a propulsion system that is quite different from existing systems. 

Because of range and flight duration, air breathing propulsion is required. In this flight regime, however, air breathing propulsion is difficult to achieve. The difficulty arises from the exponential lapse of air density and pressure with altitude. 

At FL800, the ambient air density and pressure are about 1/30th of the sea level values. At these altitudes, the subsonic forward speeds do not generate much inlet pressurization (at FL800, M:0.5, less than 10psf is available).  Therefore, turbo-machinery is needed to supply most of the intake pressurization required to compress ambient air into a powerplant working fluid of reasonable density. 

To pressurize the intake to 1 atm to FL800, an overall pressure ratio (OPR) better than 36:1 is required. Several turbo machinery stages are needed for intake pressurization. For example, at least three centrifugal compressor stages are required to provide an OPT of 30 to 40; more if an axial compressor is used. 

Because of low inlet density, the turbo-machinery is large in size, especially the first stage. 

Volume flow (corrected flow) requirements increase with altitude, which translates to larger turbomachinenary diameters. 

Pressure ratio requirements also increase with altitude, which translates to more turbo machinery stages. 

Since power is proportional to airflow for any air breathing engine, the machinery size required to process airflow for a given rated power will grow with altitude as OPT and corrected flow are increased. 

![[Screenshot 2026-05-17 at 1.38.22 PM.png]]

The figure above illustrates how machine diameter and length must change as OPR and corrected flow are increased to compensate for altitude. 

![[Screenshot 2026-05-17 at 1.44.22 PM.png]]

Flying subsonically in low density air also creates the requirement for larger thruster *capture area* or *actuator disk area* in order to achieve reasonable propulsive efficiencies that are needed to reduce fuel consumption and provide range. 

The figure above shows the relationship between the minimum thruster *capture area* needed to maintain 100 lbf thrust versus altitude, for a given propulsive efficiency. 

Two representative airspeeds are illustrated. Mach:0.80 represents the approximate upper speed limit for a subsonic jet aircraft, while Mach:0.4 represents a slower aircraft speed that reduces fuel burn. 

At FL800 and M:0.8, a 50% propulsive efficiency requires at least 1$ft^2$ capture area, which is equivalent to the nozzle exit of a small turbojet. 

If capture area can be raised to 8 $ft^2$, propulsive efficiency improves to 90%. 

At the slower speed of Mach:0.4, the same 8$ft^2$ capture area would produce only 70% efficiency-to regain 90% efficiency the capture area has to be increased to at least 30 $ft^2$: i.e.,a a propeller.

Subsonic flights at altitudes > 80 kft will favor thrusters with relatively large actuator areas (i.e a propeller driven aircraft), and the actuator size will be 2 to 3 times larger than what is common for a conventional aircraft. 

### Propulsion system options

The weight penalty associated with air handling and thermal management becomes a major discriminator when chosing propulsion for the high altitude aircraft. 

There are two powerplant candidates to consider:
	a) Turbine engines
	b) Turbocharged reciprocating engines. 

The turbojet engine would be associated with a relatively high speed aircraft of conventional size with wing loadings in the range of sailplanes and light aircraft. 

The turbocharged reciprocating engine would power a very large, very lightly built propeller driven aircraft that maximizes range and endurance. 

Fig. below shows a representative turbocharged reciprocating engine, configured for > FL800 flight regime. 

![[Screenshot 2026-05-17 at 3.30.48 PM.png|696]]

The Figure above shows a three-stage turbocharged reciprocating aircraft powerplant designed for high-altitude operation. At the center of the system is a four-cylinder piston engine connected to a propeller through a transmission. Unlike a conventional piston engine, this configuration uses multiple turbocharging stages, intercoolers, and exhaust gases to maintain engine performance in very low-density atmospheric conditions encountered at high altitude. 

Ambient air first enters the low-pressure compressor (LPC), where it is compressed before passing though a low-pressure intercooler. The cooled air then enters the intermediate-pressure compressor (IPC), followd by an intermediate-pressure intercooler. 

Finally, the air flows through the high pressure compressor (HPC) and an after cooler before reaching the throttle and entering the engine cylinder.

The use of intercoolers between compression stages is critical because air temperature rises during compression. Cooling the air increases its density, improves combustion efficiency, and reduces the risk of detonation with the cylinders. 

The exhaust gases leaving the engine are used to drive the turbocharging system. Exhaust gases first passes through the high-pressure turbine (HPT), then the intermediate-pressure turbine (IPT) and finally the low-pressure turbine (LPT). Each turbine is mechanically coupled to its corresponding compresser stage, allowing exhaust energy to power the staged compression process. After passing through the final turbine, the exhaust exits through a nozzle to the atmosphere. 

Several control mechanism used to regulate engine and turbocharger operations are also included. A waste-gate located near the top of the system allows part of the exhaust flow to bypass the turbines in order to control boost pressure and prevent turbocharger overspeed. 

Multiple variable-area nozzles are incorporated throughout the system to regulate exhaust flow, turbine work extraction, and compressor operating conditions across a wide range of altitudes and throttle settings. 

A separate cooling sunsystem is shown on the right hand side of the figure. The subsystem uses an engine coolant radiator to remove heat generated by the engine oil and coolant circits. Ambient air passes through an inlet/diffuser, across the radiator core, and exits through a variable area nozzle. Such a system is particulalry important for high-altitude operation because the low atmospheric density reduces convective heat rransfer, making themal management increasingly difficult. 

### Propulsion system selection for atmospheric science aircraft

The turbocharged powerplant is cheaper because it is built up from mass produced components from other applications which have been adapted. 

The development costs are low because of the considerable costs are low because of the considerable design heritage that survives from pre-jet age aviation development, and experience gained from previous attempts to develop turbocharged high altitude power plants. 

Although the power density of a turbine engine is higher than the reciprocating engine at normal altitudes, the reciprocating engine begins to compare favorably with turbine engine at altitudes above FL800, especially at the lower speeds where inlet pre-compression is not available. 

While it must be augmented with multiple stages of turbocharging and inter cooling for atmosphere pressure/density compensation, the reciprocating engine's weight growth with altitude is not as rapid as the pure turbine engine's mainly because the turbo machinery needed to raise OPR is confined to the induction air, which is less than 1/10th the overall air consumption. 

The power density of the turbocharged reciprocating engine is limited by core engine detonation limits not the turbo machinery, so the resulting curve of performance with altitude is *flat* extending from sea level to critical altitude where the turbo-machinery was sized to deliver rated intake airflow and pressure. 
![[Screenshot 2026-05-17 at 4.20.24 PM.png]]

Above critical altitude, the turbo-machinery can no longer sustain there airflows, so the performance curve exhibits a lapse behavior, so the performance curve exhibits a lapse behavior similar to the turbojet. 

As a design parameter, critical altitude should approximately coincide with the aircraft's design altitude and not exceed it, since the high altitude power generation capability is so dearly paid for in propulsion weight is wasted beyond that point. 

The figure below shows specific air consumption of five air breathing engine types. Of there, the spark ignited gasoline engine has the lowest specific air consumption. 

![[Screenshot 2026-05-17 at 4.25.28 PM.png]]

Owing to its near stoichiometric combustion, it utilizes all the air which is processed: a major advantage where air processing makes up most of the powerplant. In addition, the turbocharged reciprocating engine retains lower fuel consumption. 

![[Screenshot 2026-05-17 at 4.28.02 PM.png]]

The table above compares the specific weight and thrust specific fuel consumption of representative turbojet and turbocharged powerplant installations at 90 and 90kft. 

Specific weights apply to the enture propulsion unit (including drivetraints, propellers, heat exchangers, etc) and flight speeds are chosen to provide each powerplant with its inherent competitive advantage. 

Comparison shows that at FL800, the turbocharged propeller units will be slightly heavier per lbf thrust than the turbojet, but it will have lower thrust specific fuel consumption (TSFC). 

If the comparison is repeated at 90kft, the turbocharged units is somewhat lighter than the turbojet per lbf thrust and has lower TSFC.

These same trends were also observed when turbocharged reciprocating engines were compared with specialized turboprop units designed for FL900. 

These performance advantages may be exploited to a limited extent, but due to the increasing size and weight of ancillaries required to maintain altitude performance, the powerplant eventually becomes too heavy to be supported by the wing loading available. 

In order to illustrate how size and weight are increasing, the table below presents a weight breakdown for a triply charged > FL800 altitude powerplant based on a Rotax engine core.  This breakdown should be compared to an equivalent weight breakdown for a single stage turbocharged Rotax engine that is designed for FL150. 

NASA airframe/propulsion studies indicate that for subsonic airframes using modern composite materials, the maximum altitude potential for subsonic flight will be limited by powerplant growth to about FL900. 

Reliability of the turbocharged reciprocating engine will be lower than a turbine engine since it is physically more complicated. 

