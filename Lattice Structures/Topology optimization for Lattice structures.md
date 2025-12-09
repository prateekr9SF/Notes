TO is a sophisticated and effective technique that seeks to optimize the arrangement of materials within a specified design area to achieve desired objectives, often resulting in improved material utilization. 
It started with the development of initial design and transforming material into different locations making it completely different from the original. However, the practical viability of producing complex components produced through TO has historically been a significant challenge. 

Fortunately, the latest developments in AM have significantly alleviated this issue, enabling the fabrication of any complex structure. 

For instance, TO and AM were sued to build a cable mount for the vertical stabilizer for Airbus A350XWB, resulting in a single integrated part compared to 30 individual parts, that reduced weight by 30% and minimized production and installation time [[Additive Manufacturing for the new A350 XWB]]. 


A case study of Jet engine bracket topology optimization was performed by [[A case study on topology optimized design for additive manufacturing]] by achieving 65% weight reduction in the final design. Similarly, the antenna bracket for RUAG's sentinel satellite showcases a triumphant utilization of TO and AM. The optimized component surpasses the minimum rigidity requirements by over 30% and accomplished a weight reduction from 1.6Kg to 960 grams [[Analysis of Supply Chains and Advanced Manufacturing of Small Hydropower systems]], [[RUAG Satellite component]]. 

In the same way Yap et al (251), delved into the utilization of 3D printing and topology optimization in the design and production of ultralight micro-unmanned aerial vehicles. 

Furthermore, topology optimization has become a leading method in aerospace structure design, resulting in superior stiffness and significant weight reduction (add refs 23, 24, 251, 303-307)

Traditional sequential design processes often limit the full potential of TO and AM. To overcome this, current research focuses on design of high performance multi-scale structures appropriate for AM and incorporating AM constraints into the optimization process to achieve continuous integration of design and manufacturing (308, 312). 

Various TO approaches have been explored, including lattice structural design thought SIMP, Homogenization and multi-scale topology methods. 


## Solid isotropic material with penalization (SIMP)

The SIMP, or power law approach, proposed by Refs (add refs 313, 314) represents the material allocation in a design space using a scalar field, where $\rho=1$ signifies solid and $\rho=0$ indicates empty. This integer-programming problem is eased for allowing the intermediate densities during optimization. Despite variations in relative density values, the material within each element is treated as isotopic and homogenous (add ref 274). 

The combination of mapping and density-based methods in lattice structure optimization can lead to a simplified lattice configuration, with a tendency towards continuous and gradient density distribution. 

Several studies have explored these advanced approaches for optimizing lattice structures. 

Zheng et al [[Efficient Design-Optimization of Variable-Density Hexagonal Cellular Structure by AM]] introduced a variable-density hexagonal lattice structural optimization method to redesign an aero-bracket, that incorporated topology optimization, producing an optimal density distribution mapped into an explicit cellular structure. 

Song et al [[Design optimization of Irregular Cellular Structure for Additive Manufacturing]] proposed an irregular lattice structural modeling technique based on tangent circles, automatically generating irregular lattice structures. 

Similarly, [[Evaluation of Topology-optimized lattice structures manufactured via selective laser melting]] employed the SIMP technique to optimize a single lattice's structural topology, for lightweight application manufactured using selective laser melting technology. 

Additionally [[Lattice infill structure design of topology optimization considering size effect]] investigated size effects in lattice infill design at micron or nanoscale, combining single scale lattice infill design with couple stress theory. 

Montemurro et al (262) validated optimized topologies for architected lattice structure through density-based topology optimization with NURBS representation using stereo-lithography for manufacturing. 

Wang (add ref 4, 319) proposed an efficient design approach for 3D multi-scale graded lattice structures through t density-based TO, employing a Parameterized Interpolation of Lattice Structure model. 

Zhao [[Design and optimization of graded lattice structures with load path-oriented reinforcement]] introduced a load path method for designing and optimizing functionally graded lattice structures, achieving significant improvements in specific stiffness and strength-weight ratio. 

Furthermore (320) proposed a TO-based self supporting lattice for use as an infill structure offering cost efficiency and improved mechanical properties. 

Liu et all (328) designed a lightweight sandwich aircraft spoiler using topology optimization and lattice structure techniques, achieving significant weight reduction while maintaining mechanical properties. 

These studies collectively contribute to advancing the optimization and design of lattice structures for various aerospace engineering applications. 

