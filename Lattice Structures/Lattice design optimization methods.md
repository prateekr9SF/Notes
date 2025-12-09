AM offers significant flexibility for unique designs in developing customized, multi-scale, and multi-material high-performance aerospace structures. 

While manufacturability of such intricate and novel structures is no longer a critical concern with AM, the emergence of new opportunities necessitates further refined and effective design approaches. 


To this end, considerable literature has focused on computational optimization for the design of performance structures in literature (add refs 260-265). 


## Size and shape optimization

In contrast of traditional hit and trial approaches, the concept of size and shape optimization has garnered significant attention from both academic and industrial circles due to its efficiency and effectiveness (add refs 266, 267). 


The optimization involves classifying desired performances as objectives or constraints and treating them as explicit functions with respect to design parameters (add refs 268, 269). These design parameters typically pertain to the size, arrangement and shape of the unit cell building lattice structure (add refs 79, 270). 

The ultimate goal of size and shape optimization is to discover an optimal solution by fine-tuning the structural and material parameters in demand to attain the best feasible performance for the objective function while adhering to design and manufacturing constraints. 

After parameterizing lightweight materials and structures, numerical simulation modeling methods, such as finite element analysis, can be utilized to evaluate he responses of objectives and constraints based on the design space.  

In the realm of lattice structures optimization, the design primarily focuses on unit cells, their arrangement, and optimization due to their direct impact on structural properties. Various methods, including implicit surface-baed, primitive-based and topology optimization methods , are used to design unit cells, chosen based on the problem type. 

To efficiently design lattice components, researchers commonly employ predefined lattice structures. These structures allow for the evaluation of effective material properties using homogenization techniques. For pre-defined unit cell shape, homogenization can be conducted offline before optimization, enabling the generation of structures with complex geometric features at a lower computational cost to single-scale approaches. 

In the case of macro-scale optimization, every element there is a single design variable, volume fraction or thickness. To expand the solution space, the parameterization of unit cells can be extended. For example, the unit cell shown in the Figure below![[Screenshot 2025-11-18 at 4.50.32 PM.png]]

incorporates two superimposed geometric patterns, an X shape and a plus shape, each with its own thickness, allowing for more variations in the resulting elasticity tensor. The number of design variables per element can be further increased by assigning individual thickness to each geometric primitive, as indicated by different colors. 

Wang (add ref 4, 275) demonstrated optimized graded lattice structures in 2D and 3D with multiple design variables per macro element. Similarly, Imediegwu et al (see ref 272) used a lattice cell with seven independent parameters for 3D optimization. 

Over the recent few years, significant research has been dedicated to size and shape optimization in the realm of lightweight aerospace structures (add refs 68, 69, 268, 276, 277). 

This encompasses a broad range of structures, including strut-based lattices (add ref 278-282), TPMS-based lattices (80, 88, 283, 284), bio-inspired lattices (32, 285, 286), auxetic structures (287-289) and honeycombs (281, 282, 290, 291) structures. 

Despite the numerous advantages of size and shape optimization in lightweight structures, it also presents several challenges. One significant challenge is the computational complexity associated with evaluating multiple combinations of design parameters (add ref 299). This complexity can lead to long computation times and require substantial computational resources. Additionally, a more dimensional design space space is required for increasing the number of design variables. Which makes the problem very complex, impacting computational efficiency and making the identification of the global optimal solution difficult (add ref 300). 

Defining suitable objective functions that precisely show required performance criteria is another obstacle, as conflicting objectives need to be balanced, and various constraints must be incorporated. Moreover, size, and shape optimization algorithms can be sensitive to initial conditions, necessitating careful selection of starting points and potential manual interventions. 

Manufacturing constraints, such as material properties and geometric feasibility, must also be considered to ensure practicality. Furthermore, validating optimization designs through physical testing or prototyping can be time-consuming and costly. Interpreting trade-offs and understanding the underlying reasoning behind optimal designs can be complex, requiring expert judgement. 

Overcoming these challenges in size and shape optimziation demands a multidisciplianry comprehensize appraoch that combines computational methods, domain knowledge, and practical considerations to achieve relaible and feasible lightweight structure. 

Another approach to lattice optimization through topology optimization: [[Topology optimization for Lattice structures]]




