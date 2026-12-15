
## Authors

Karpuk, Liu and Elham 

## Central idea

The paper presents a multi-fidelity aircraft design optimization framework for a long-range BWB incorporating four advanced airframe technologies:

- Active flow control through boundary layer suction
- Active load alleviation to reduce structural weight. 
- Boundary layer ingestion
- Advanced structural concepts and lightweight materials. 

The authors combine SUAVE for conceptual aircraft design and mission analysis, AVL for low-fidelity aerodynamics, and SU2 for high-fidelity aerodynamic shape optimization. 

The central finding is that conventional low-fidelity aerodynamic methods substantially overestimate BWB performance because they inadequately capture wave drag.

High-fidelity adjoint-based shape optimization is therefore essential to realizing the predicted fuel savings. 

## Aerodynamic optimization problem

The BWB is designed for 300 passengers, a range of 8,099 nautical miles and a cruise Mach number of 0.85. 

The aerodynamic shape optimization employs the SU2 discrete adjoint, free-form deformation (FFD) and the SLSQP optimizer. 

The optimization achieves a 77% reduction in inviscid drag relative to the initial BWB configuration. 

## Limitations

The predicted fuel savings rely on several optimistic technology assumptions:

- Laminarization of 80% of the aircraft area
- Structural weight reduction of 20%
- Reduction of the limit load factor to 1.5g through active load alleviation. 
- Improvement in propulsive efficiency of 5% through bLI. 

The weight and power requirements of the boundary layer suction system are not accounted for. Furthermore, detailed structural optimization and comprehensive stability and control analyses remain future work. 

## Principal takeaway

Low-fidelity conceptual design alone is insufficient for unconventional transonic aircraft configurations such as the BWB. Incorporating high-fidelity aerodynamic shape optimization early in the aircraft design process is critical to accurately predicting aircraft-level performance and realizing the potential benefits of advanced aircraft technologies. 






