This section describes the optimization of  a support beam from a civil aircraft produced by Messerschmit-Bolkow-Blohm GbBH, Munchen, BRD.  

The structure, shown below, has the function of carrying the floor in the fuselage of an Airbus passenger carrier and must meet the following requirements:

1) The upper and lower surfaces must be planar and the distance between them cannot be changed.
2) The maximum Von Mises stress should not exceed 385 $N/mm^2$ 
3) there must be a number of holes in the structure to allow for wires, pipes, etc, to pass through. 

The purpose of the optimization is to find the shapes of the holes that minimize the weight of beam while not violating any of the requirements mentioned above. 

![[Screenshot From 2026-06-26 14-36-14.png]]

Only the right-hand-side of the beam is modeled and the figure below shows the finite element mesh used for analysis of the initial structure.![[Screenshot From 2026-06-26 14-39-05.png]]

The data for the initial structure are found to be:

	Volume: 1.07 E6 $mm^3$
		Deflection: 10.1 mm
		Max. stress: 292 N/mm^2

The prescribed upper limit on deflections in the vertical direction is 9.4 mm, so the initial design is infeasible by at least 7.4 \% because the displacement based finite element method overestimates the stiffness of the structure. 


To perform optimization via variation of the boundaries of the holes, we represent these boundaries by $b-splines$ , and introduce a number of master nodes in order to give the system sufficiently many design parameters for the optimization. 

During the optimization of this problem, the stress constraint never becomes active. The final design has the following data:

	Volume: 1.02 E6 mm^3
	Deflection: 9.4 mm
	Max. stress: 373 N/mm^2

Hence, with this model, we manage to create a feasible design and save 5.2% of the volume.  The optimized geometry is shown below:

![[Screenshot From 2026-06-26 14-48-38.png]]


The fact that the possible volume reduction even with a *b-spline* model is rather modest leads to the suspicion that the three-hole topology is not well suited for a structure of this type. it is therefore tempting to start the redesign procedure by a topology optimization. 

## Using Topology Optimization

The topology optimization requires a volume constraint to be defined. The topology optimization system will then distribute the available volume in the available domain such that the stiffness is maximized. 
The system enables the user to specify regions or boundaries which are required to be solid, that is, of density 1.  We shall use this facility in the present example because the function of the structure requires that the outer contour, except for the left vertical symmetry boundary, remains unchanged.

The original geometry with three circular holes of radius 150mm has a volume of 1.07E6 mm^3. A full beam has a volume of 1.92E6 mm^3, i.e., the volume of the initial geometry is 56% of that of a full beam. '

![[Screenshot From 2026-06-26 15-08-15.png]]

A topology optimization with a bound on the volume corresponding to the volume of the initial structure with three circular holes and no additional requirements was initially attempted.  In addition to the volume constraint, we require the rum of the structure to remain solid. The resulting topology is shown above. It is evident that a number of holes allowing for the necessary passage of wires, pipes, etc, have emerged. 

We shall now attempt a shape optimization based on this topology. We therefore return to the original definition of the problem, i.,e, minimize volume with a bound on displacement and stress. 

The problem is a difficult one because the overall impression if the type of the structure is that it is on the interface between a disk and a frame or truss structure.

Thus the division of the geometry into design elements is relatively complicated. Furthermore, while creating the shape optimization model, we shall have to take a number of practical considerations into account:

1) Due to the cost of manufacture, the complexity of the geometry should be kept at a minimum, i.e, there is a limit to the number of holes that are practical for a structure like this. 
2) The sizes of the individual holes should be comparable to the holes of the initial structure in order to allow for the passage of the same components. 


The figure above illustrates the modifications that have been imposed on the optimized topology and the resulting initial finite element model is show in the figure below. ![[Screenshot From 2026-06-26 15-29-43.png]]

The structure shown above has the data:

		Volume: 1,10 E6 mm^3
		Deflection: 6.0 mm
		Max. stress: 227 N/MM^2

The volume of this geometry is slightly larger than the volume of the initial geometry with three circular holes. However, due to the topology optimization, this geometry has significantly larger stiffness. 

CAOS proceds by reducing the volume significantly. Because of the structure's resemblance with a truss structure, small relocations of the master nodes may lead to large distortions of the finite element mesh. It has therefore been necessary to perform a redefinition of the finite element mesh topology on half way between the initial and the final designs. The final design is shown below:
![[Screenshot From 2026-06-26 15-35-02.png]]

and has the data:

	Volume: 0.624E6 mm^3
	Deflection: 9.4 mm
	Max. Stress: 3.05 N/mm^2

The volume is reduced by 42% in comparison with the initial design with circular holes. The final geometry is a frame-like structure. The stress constraint is not active because, for practical reasons, a minimum thickness is specified for the members of the resulting geometry. 

Unfortunately, the geometry of the solution introduces the problem of stability which is not covered by CAOS. It is also a problem that the generation of a suitable finite element mesh for a very thin-webbed structure like this difficult and often requires the topology of the mesh to be redefined. 

However, the use of membrane elements for  a problem like this creates a result that is rich in the sense that it has details that could never have been found by the use of a dedicated system for truss or frame optimization. 