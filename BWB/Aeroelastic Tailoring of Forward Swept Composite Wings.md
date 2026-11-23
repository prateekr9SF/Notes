## Authors
Weisshaar 1981

## Central takeaway

Composite fiber orientation can be used to introduce bending-torsion coupling that passively modified aerodynamic load distribution, divergence speed, and lateral control effectiveness. For forward-swept wings, appropriately oriented fibers can counteract the destabilizing washin caused by wing bending, without necessarily increasing structural weight. 

## Structural tailoring mechanisms

- Bending-torsion coupling: The laminated wing-box structure is characterized by bending stiffness $EI$, torsional stiffness $GJ$, and coupling stiffness $K$. These depend on the laminate properties, fiber orientations, and wing box geometry. 

- Washout for forward sweep: Orienting fibers forward of the structural reference axis can produce nose-down twist under upward bending, counteracting the natural washin tendency of forward-swept wings. 

- Fiber orientation as a design variable: The examples maintain constant structural weight while varying the orientation of 65% of the laminate fibers. 

- Sweep-anisotropy interaction: The aeroelastic effects of geometric sweep can be modified or counteracted through structural anisotropy.

- Aeroisoclinic tailoring: Certain fiber orientations produce deformation without changing the wing's lift-curve slope or spanwise center-of-pressure position relative to its rigid counterpart. 

## Mathematical formulation

The structural model uses coupled bending and torsional equilibrium equations: $$ (EIh^{"} - K \alpha')^{"} = p(y)$$
$$(-K h^{"} + GJ \alpha')' = -t(y)$$

where $h$ is bending displacement, $\alpha$ is twist, and $p(y)$ and $t(y)$ represent distributed loading and torque. The paper introduces coupling ratios: $$ k = {K}{EI} $$ and $$g = {K}{GJ}$$.
The effective local angle of attack change is $$\alpha_e = \alpha - \frac{dh}{dy} tan \Lambda$$

## Scientific subtlety

Aerodynamic incidence depends on both structural twist and bending slope when the wing is swept. Therefore, the effects of bending-torsion coupling cannot be considered independently of wing sweep. 

The authors subsequently develops closed-form expressions for flexible-wing lift effectiveness, bending moment, and spanwise center-of-pressure position. 


## Aeroelastic performance and tradeoffs

- Tailoring characteristic (Divergence resistance): Forward-oriented fibers can substantially increase divergence speed. 

- Tailoring characteristic (Spanwise load redistribution): Fiber orientation controls inward or outward center of pressure movement

- Tailoring characteristic (Lift effectiveness): Certain laminate orientations preserve rigid wing lift effectiveness

- Tailoring characteristic (Lateral control effectiveness): Forward-swept wings benefit from fiber orientations that counteract washin

- Tailoring characteristic (Aspect ratio): Tailoring remains beneficial at relatively high aspect ratios, but eventually becomes insufficient without additional structural material

- Tailoring characteristic (Wing taper): Taper reduces the available structural tailoring effectiveness in the investigated configurations

An important results is that fiber orientation maximizing divergence speed does not coincide with that maximizing lateral control effectiveness. 

## Center of pressure movement

The center of pressure movement is a consequence of aeroelastic load redistribution. For a forward swept-wing subjected to aerodynamic lift as shown below:
![[Screenshot 2026-11-23 at 12.15.56 AM.png]]

The paper identifies the following interaction:

1. Aerodynamic loading bends the forward-swept wing upward.
2. Wing sweep causes bending deformation to change the local incidence. 
3. This can increase the local angle of attack toward the outboard wing, producing a wash-in tendency. 
4. The resulting aerodynamic load redistribution moves the spanwise center of pressure outward. 
5. The increased outboard loading can further amplify deformation, contributing to the instability. 

The outward CP movement is therefore an indicator of an unfavorable aeroelastic response. 

Weisshaar notes that outboard CP movement also has unfavorable implications for wing-rrot stresses. The paper introduces nondimensional parameter: $$ \Delta \overline{y} = \frac{\overline{y}_{CP}as- \overline{y}_{CP}rig}{\overline{l}} $$

where $\overline{y}_{CP},as$ is the spanwise CP of the aeroelastic wing, $\overline{y}_{CP},r$ is the spanwise CP for the rigid wing and $l$ is the semispan measured perpendicular to the fuselage. 

In the paper, for the forward swept wing, certain fiber orientations produce extreme outward CP movement, and divergence occurs over a small range of orientations. 


Fiber orientation strongly influences the spanwise center of pressure. For the high-aspect ratio forward-swept wing, unfavorable washin coupling produces extreme outward center of pressure movement and can cause divergence. 

Tailoring affects both global lift characteristics and the distribution of structural loads


![[Screenshot 2026-11-22 at 11.54.07 PM.png]]


![[Screenshot 2026-11-22 at 11.54.22 PM.png]]


## Limitations identified in the paper

- Static aeroelasticity only: The analysis addresses divergence, lift redistribution, and aileron effectiveness. Flutter effects are not established. 

- Simplified structural representation: The model uses a laminated box beam with rigid vertical webs and assumes zero chord-wise curvature

- Aerodynamic modeling: Closed-form solutions employ strip theory, while the more general planform calculations use the Weissinger L method. 

- Experimental validation: The author acknowledges that the simplified-model predictions require further comparison with experimental results over a broad range of configurations. 

- Limited design variables: The examples vary fiber orientation at constant structural weight rather than performing a general minimum-mass optimization. 


## Relevance to PAT applied to BWB

The established principles are relevant to BWB PAT in the three ways:

1) Directional stiffness can control aerodynamic loading structural anisotropy changes the aeroelastic deformation and, consequently, the spanwise aerodynamic load distribution. 

2) Tailoring objectives can compete: The stiffness distribution that maximizes divergence resistance need to maximize control effectiveness or preserve a desirable center-of-pressure position. 

3) Geometry and structural coupling must be considered together: Wing sweep, aspect ratio, taper, and laminate orientation collectively determine the aeroelastic response. 


