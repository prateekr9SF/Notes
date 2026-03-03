This note summarizes "Design of the Blended Wing Body Subsonic Transport" by R.H. Liebeck

## Introduction

In 1988, when NASA LRC's Dennis Bunshell asked the question: is there a renaissance for the long-haul transport ?", there was a cause of reflection. In response, a brief preliminary design study was conducted at McDonnell Douglas to create and evaluate alternative configurations. 

A preliminary configuration concept![[Screenshot 2026-01-20 at 2.00.06 PM.png]] shown above, was the result. Here, the pressurized passenger compartment consisted of adjacent parallel tubes, a lateral extension of the double-bubble concept. 

Comparison with a conventional configuration airplane sized for the same design mission indicated that the blended configuration was significantly lighter, had a higher L/D, and had substantially lower fuel burn. 

This paper is intended to chronicle the technical development of the Blended-Wing-Body concept. Development is broken into three somewhat distinct phases: formulation, initial development and feasibility and finally a description of the current Boeing BWB baseline airplane. 

## Formulation of the BWB Concept

Defining the pressurized passenger cain for a very large airplane offers two challenges:

	The square-cube law shows that the cabin surface area per passenger available for emergency egress decreases with increasing passenger count. 
	
	Cabin pressure loads are most efficiently taken in hoop tension. 

Thus, the early study began with an attempt to use circular cylinders for the fuselage pressure vessel. The engines are buried in the wing root, and it was intended that passengers could egress from the sides of both the upper and lower levels. 

Clearly, the concept was headed back to a conventional tube and wing configuration. Therefore it was decided to abandon the requirement for taking pressure loads in hoop tension and to assume that an alternate efficient structural concept could be developed. Removal of this constraint became pivotal for the development of the BWB. 

Add text here about why this concept is better than the CTW.



![[Screenshot 2026-01-20 at 2.15.40 PM.png]]

The disk fuselage configuration shown above has been used to describe the germination of the BWB concept. Synergy of the basic disciplines is strong.

The fuselage is also a wing, an inlet for the engines, and a pitch control surface. Verticals provide directional stability, control and act as winglets to increase the effective aspect ratio. 

Blending and smoothing the disk fuselage into the wing achieved transformation of the sketch into a realistic airplane configuration. 

In additional, a nose bullet was added to offer cockpit visibility. This also provides additional effective wing chord at the centerline to offset compressibility drag due to the un sweeping of the isobars at the plane of symmetry. 

Modern supercritical airfoils with aft camber and divergence trailing edges were assumed for the outer wing, whereas the center body was to be based on a reflexed airfoil for pitch trim. A proper spanload implied a relatively low lift coefficient due to the very large center body chords. 

The airfoil LW102A was designed for $c_l:0.25$ and $c_{mc/4}=\pm 0.03$ at Mach:0.7, was used. The resulting airfoil section is shown in Fig. below along with a planform indicating how pitch trim is accomplished via center body reflex.

![[Screenshot 2026-01-20 at 2.26.20 PM.png]]

Blending of this center body airfoil with the outboard supercritical sections yielded an aerodynamic configuration with a nearly elliptic spanload.

At this early stage of BWB development, the structurally rigid center body was regarded as offering free wingspan. 

Outer wing geometry was essentially taken from a conventional transport and bolted to the side of the center body. The result was a wingspan of 349ft, a trapezoidal aspect ratio of 12, and a longitudinal static margin of \15%, implying a requirement for a fly-by-wire control system. 

The aft engine location, dictated by balance requirements, offered the oppurtunity for swallowing the boundary layer from that portion of the centerbody upstream of the inlet., a somewhat unique advantage of the BWB configutation. 

A mail slot inlet was designed with the assumption that such an inlet could be designed to provide uniform flow and efficient pressure recovery at the fan ace of the engines. 

Two structural concepts, show below were considered for the center body pressure vessel. Both required that the cabin be composed of longitudinal compartments to provide for wing ribs 150 inches part to carry the pressure load. 


![[Screenshot 2026-01-20 at 2.38.40 PM.png]]

The first concept used. a thin, arched pressure vessel above and below each cabin, where the pressure vessel skin takes the load in tension and is independent of the wing skin. 

A thick sandwich structure for both the upper and lower wing surfaces was the basis for the second concept. In this case, both cabin pressure loads and wing bending loads are taken by the sandwich structure. 

A potential safety issue exists with the separate arched skin.

if a rupture were to occur in the thin arched skin, the cabin pressure would have to be borne by the wing skin, which must in turn be sized to carry the pressure load. This, once, the wink skin is sized by this condition, in principle, there is no need for the inner pressure vessel. 

Consequently, the thick sandwich concept.was chosen for the centerbody structure. 

As a tailless configuration, the BWB is a challenge for flight mechanics, and the early control system architecture is shown in the isometric view below:



![[Screenshot 2026-01-20 at 2.51.04 PM.png]]

Future generations of BWB designs would begin to address constraints not observed by this initial concept, but the basic character of the aircraft persists to this day. 

## BWB Design Constraints

As an integrated airplane configuration, the BWB must satisfy a unique set of design requirements:

### Volume

Passengers, cargo and systems must be packaged within the wing itself. This leads to a requirement for the maximum thickness-to-chord ratio on the order of 17%, a value that is much higher than is typically associated with transonic airfoils. 

## Cruise Deck Angle

Because the passenger cabin is packaged within the center body, the center body airfoils must be designed to generate the necessary lift at an angle of attack consistent with the cabin deck angle requirements (typically less than 3 degrees). Taken by itself, this requirement suggests the use of positive aft camber on the center body airfoils. 


## Trim

A BWB configuration is considered trimmed (at the nominal cruise condition) when the aerodynamic center of pressure is coincident with the center of gravity, and all the trailing edge control surfaces are faired. 

Positive static stability requires that the nose-down pitching moment be minimized. This limits the use of positive aft camber and conflicts with the preceding deck angle requirement. 


### Landing Approach Speed and Altitude

BWB trailing edge control surfaces cannot be used as flaps because the airplane has no tail to trim the resulting pitching moments. Trailing-edge surface deflection is set by trim requirements, rather than maximum lift. Therefore, the maximum lift coefficient of a BWB will be lower than that of a conventional configuration, and hence, the wing loading of a BWB will be lower. 

Also, because there are no flaps, the BWB;s maximum lift coefficient will occur at a relatively large angle of attack, and the flight attitude during approach is correspondingly high. 

## Buffet and Stall

The BWB planform causes the outboard wing to be highly loaded. This puts pressure on the wing designer to increase the outboard wing chord and washout, which degrades cruise performance. A LE slat is required outboard for low-speed stall protection. These issue apply to a conventional configuration, but they are exacerbated by the BWB planform. 


### Power for Control Surface Actuation

Tailless configurations have short moment arms for pitch and directional control, and, therefore, multiple, large, rapidly moving control surfaces are required. 

Trailing-edge devices and winglet rudders are called on to perform a host of duties, including basic trim, control, pitch stability augmentation, and wing load alleviation.  Because some of the control surfaces can perform multiple functions, control surface allocation becomes a critical issue. The mere size of the inboard control surfaces implies a constraint on the airfoil design to minimize hinge moments. 

Hinge moments are related to the scale of the control surface as follows:
	The area increases with the square of the scale, and, in turn, the moment increases with the cube of the scale. Once the hydraulic system is sized to meet the maximum hinge moment, the power requirement becomes a function of rate at which a control surface is moved. 

If the BWB is designed with a negative static margin (unstable), it will require active flight control with a high bandwidth, and the control system power required many be prohibitive. 

Alternatively, designing the airplane to be stable at cruise requires front-loaded airfoils, washout, and limited (if any) aft camber. This implies a higher angle of attack, which, in turn, threatens the deck angle constraint. 


## Configuration Definition and Sizing

The double-deck BWB interior was configured with 10 150-in wide passenger cabin bays, with cargo compartments located outboard of the passenger bays and fuel in the wing, outboard of the cargo. 

Considerations and constraints included weight and balance, maximum offset of the passengers from the vehicle centerline (ride quality) and the external area of the cabin. Because this is the surface area of the pressure vessel, the extent of this area has a significant effect on the structural weight of the center body. The cabin partitions are in fact, wing ribs that are part of the primary structure. 

### Aerodynamics

Some insight into the aerodynamic design of the BWB is provided in the figure below.

![[Screenshot 2026-01-20 at 8.36.21 PM.png]]where the trade between wing chord, thickness, and lift coefficient is shown. 

The outboard wing is moderately loaded, similar to a conventional configuration, where drag is minimized with a balance between the wetted area and shock strength. Moving inboard, the centerbody, with its very large chord, calls for correspondingly lower section lift coefficients to maintain an elliptic spanload.  The low section lift requirements allows very thick airfoils for packaging the passenger compartment and trailing edge reflex for trim. 

Naview-Stokes CFD in both the inverse design and direct solution modes was employed to define the final BWB geometry. A solution shwoing pressure distribution at the modcruise condition is shown below:

![[Screenshot 2026-01-20 at 8.41.39 PM.png]]

The typical shock on the outboard wing is smeared into a compression wave on the centerbody. The Flow pattern on the centerbody remained essentially invariant with angle of attack, and flow separation is initiated in the kink region between the outboard wing and the centerbody. 

Outer wing flow remains attached, providing lateral control into the stall regime. Similarly, the flow over the centerbody remains attached and provides a nearly constant flow environment for the engine inlets. This flow behavior is a consequence of significant lateral flow on the centerbody that provides a three dimensional relieve of compressibility effects. However, the relief on the centerbody is traded for a transonically stressed flow environment in the kind region. This is the ideal spanwise location for the stall to begin, from a flight mechanics point of view: The ailerons remain  effective, and pitch up is avoided. 


## Stability and Control

During development of the second generation BWB, it was assumed and accepted that the airplane would be statically unstable to achieve high cruise efficiency (L/D). 

The low effective wing loading meant that trailing edge flaps woule not be required, but a leading edge slat on the outboard wing is required for the same reason as that on a conventional airplane. The simple-hinged trailing edge control surfaces function as elevons. Flight-critical stability augmentation and envelope protection was considered a requirement. 


![[Screenshot 2026-01-20 at 8.53.28 PM.png]]The outboard elevons are the primary pitch and roll controls because they have the largest lever arm about the center of gravity. 

The figure above shows the pitch authority of the individual elevons, as well as the locus on their effective centers of pressure. Note that they yield relatively short lever arms about the center of gravity, and even shorter lever arms about the landing gear for takeoff rotation. 

However, total control power is substantial due to the full span of elevons. The winglets with rudders provide primary directional stability and control. For the flow speed engine-out condition, the outboard elevons become split drag rudders. 

## Structure

The unique element of the BWB structure is the centerbody. As the passenger cabin, it must carry the pressure load in bending, and as a wing, it must carry the wing bending load. 

Peak wing bending moment and hear for the BWB is on the order of one-half of that of the conventional configuration. The primary challenge was to develop structural concept to absorb the cabin pressure load. 

Unlike a wing, which rarely experiences its design load, the passenger cabin sees its design pressure load on every flight. Thus on the basis of fatigue alone, the centerbody should be built from composites due to their comparative immunity to fatigue. 

![[Screenshot 2026-01-20 at 9.03.28 PM.png]] The overall structural concept selected for this NASA-sponsored study is shown above.

Outboard wing structure is essentially conventional and was assumed to be composite. The centerbody structural hell was based on two candidate concepts: a 5 in chick sandwich, or a skin plus 5-inch deep hat section stringers. 

A global finite element model was analyzed for the combined pressure and wing bending loads on the centerbody. 

