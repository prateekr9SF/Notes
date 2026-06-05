A swept wing of a control surface is especially important with respect to aeroelastic effects. In this case, the bending and torsion deflection contribute considerably to the twist angle of the airfoil sections.

Twist angle caused by these is shown below:
![[Screenshot 2026-06-04 at 3.47.43 PM.png]]

The change in slope of the elastic curve between any two points on the beam is equal to the area under the $M/EI$ diagram between points shown in figure below 
![[Screenshot 2026-06-04 at 3.48.56 PM.png]]

and expressed as $$\phi_A - \phi_b = \int_{B}^{A} \frac{M}{EI} dy$$

where I is the moment of inertia of wing box, E is the young's modulus. 

The deflection of point A of the elastic curve of the beam from a tangent to the elastic curve at point B is equal to the moment of the area under the $\frac{M}{EI}$ diagram between points taken about point A. 

$$\delta_{AB} = \int_{B}^{A} \frac{M \tilde{y}}{EI}dy$$
where $\tilde{y}$ is the distance between centroid of elastic load $M/EI$ and point A. 

To consider the chordwise deflection (torsion), the concept of the structrual elastic axis (also called the shear center) is introduced and is shown in below:

![[Screenshot 2026-06-04 at 3.56.27 PM.png]]

The angular deflection due to torsinon about the elastic axis between point A and B ![[Screenshot 2026-06-04 at 3.57.36 PM.png]] shown above and is expressed as:

$$d \theta = \frac{T}{GJ} dy $$
$$\theta_A - \theta_B = \int_{B}^{A} \frac{T}{GJ} dy$$
The change in angle of attack on the strip due to the structural deflection is $$\Delta \alpha_{FLEX} = \theta cos \Lambda - \phi sin \Lambda $$
where $\theta$ is the twist due to torsion: $$\theta = \int_{0}^{B} \frac{T}{GJ} dy$$
and $\phi$ is the slope of bending deflection: $$\phi = \int_{0}^{A} \frac{M}{EI} dy$$

it is obvious from the above equation that changes in airload due to structural deflection on a straight wing are mainly due to torsional loads and that bending loads contribute more and more as the sweep increases. 

Less obvious is the fact that the bending induced deflection on an aft swept wing tends to decrease the bending moment on the wing (shifting the center of pressure inboard) and conversely the bending induced deflection on a swept forward wing tends to shift the loads outboard and increases the bending moment on the wing. 



