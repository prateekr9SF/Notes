Each coupled variable can be mapped in either conservative or consistent form. 

Conservative mappings preserve integral values. For them, them the sum of coloum entries of all columns of the mapping matrix is one. This type of mapping is usually applied to integral values such as forces. 

Consistent mapping is usually applied to values such as fluxes and densities. 


## Additional note

In partitioned aeroelastic simulations, the aerodynamic and structrual solvers typically employ non-matching surface mehses at the fluid-structure interface. Consequently, quantities echanged between the two solvers must be interpolated between discretizations that generally differ in mesh density, topoogy and nodal distribution. The choice of interpolation strategy is critically important becasue inappropriate transfer schemes can violate fundamental physics principles, leading to numerical instability, nonphysical energy generation, or inaccurate aeroelastic behavior. For this reason, aerodynamic forces are generally transferred using conservative schemes, while structrual displcements re transfered using consistent mapping schemes. 

The transfer of aerodyamic loads from the fluid solver to the structrual solver must preserve the total resultant force and moment acting on the interface. Physically, the aerodynamic tractions computed by the CFD solver represent distributed surface loads that generate structrual deformation and elastic stresses within the airframe. If the interpolation procedure alters the integrated load magnitude or moment balance during transfer, the structural solver will receive a force field that no longer corresponds to the true aerodynamic loading condition. This can lead to incorrect stress distributions, inaccurate structrual deformation, and potentially unstable aeroelastic coupling behavior. 

A conservative mapping scheme enforces equilibrium of the transfered loads by ensuing that the total integrated force and moment are preserved across the interface. Mathematically, if $\mathbf{f}_f$ denotes the aerodynamic force fector on the fluid mesh and $\mathbf{f}_s$ denotes the mapped force vector on the elastic mesh, a conservative transfer operator satisfies $$ \sum_i \mathbf{f}_{j,i} = \sum_j \mathbf{f}_{s,j}$$
along with the preservation of the corresponding resultant moments. This guarantees that the total work transmitted between the fluid and structrual domains remains physically meaningful. Conservative force transfer is particulalry important in large-scale aeroelastic somulations involving highly non-uniform meshes, where local interpolation errors can otherwise accumulate into significant global load imbalances. 

In contrast, the transfer of structural displacements from the structrual solver back to the fluid solver is governed primarily be geometric compatibility rather than global conservation. The aerodynamic mesh deformation procedure requires a smooth and accurate representation of the structrual motion in order to preserve the integrity of the CFD mesh and corectly update the aerodynamic interface. 

A consistent mapping scheme therefore seeks to reproduce the structrual displacement on the aerodynamci surface mehs. In particuralry, rigid-body motions and amooth elastic deformations should be transferred without introducing artificial discontinuities. 

mathematically, if $\mathbf{u}_s$ represents the structural displacement field and $\mathbf{u}_f$ denotes the mapped aerodynamic surface displacemment, a consistent interpolation operator attempts to satisfy $$ \mathbf{u}_f = \tau_{s \rightarrow f}(\mathbf{s}_s)$$

while preserving the spatial characteritics of the original deformation field. The primarly objective is not convervation of a globally integrated quantity, but rather accurate geometric reconstruction of the interface motion. This is especially important because the CFD solution is highly sensitive to local geometric perturbations, particulalry in transonic aeroelastic simulations where small shape changes significanlty alter shock structures, pressure distributions, and aerodynamic stability characteristics. 




## Nearest-Neighbor mappings

A simplistic method that merely requires vertex position information and works purely local. A data point at the target meth is assigned the value at the data point of the source mesh that is the closest to its position. 

This results in a first order accuracy. It is the obvious choice for identical vertex positions, but can also be used as a first step in the development of a prototype of a coupled simulation. 

### Radial Basis Function

A method that requires no topological information, projection of search algorithms and works well on general non-forming meshes.  There are various choices for the basis functions. Those implemented in preCICE are listed below. 
![[Screenshot From 2026-05-07 13-55-32.png]]

While RBFs in principle have a global support, resulting in dense system matrices for the interpolation, the support of the basis function can be restricted to a smaller area. This substantially reduces the communication requirememnts between the  solvers and computational complexity. 

Gaussian and Thin Plate Splines are most widely used. Both are global, but can be restricted to a bounded support by introducing a cut-off radius. This allows to use the well known properties of these functions while retaining local communication. 

## Additional note on RBF

The fundamentla idea underlyingg RBF interpolation is that the transfered field is represented as a weighted sum of radially symmetric basis functions centered at source mesh points. Given a set of source nodes $\mathbf{x}_i$ , the interpolated quantity at an arbitrary target location $\mathbf{x}$ is expressed as $$s(x) \sum_{i = 1}^{N} \lambda_i \Phi (|| \mathbf{x} - \mathbf{x}_i) || ) $$
where $N$ is the number of nodes, $\lambda_i$ are the interpolation coefficients, $\Phi(r)$ is the radial basis function and $r = || \mathbf{x} - \mathbf{x_i}||$ denotes the Euclidean distance between the nodes. 

The unknown coefficients are obtained by enforcing interpolation consistency at every source node. Specifically, the interpolated field evaluated at source node $\mathbf{x}_i$ must equal the known value $\mathbf{u}_i$ : $$ u_i = \sum_{j =1}^{N} \lambda_j \Phi(||{{\mathbf{x}_i - \mathbf{x}_j ||}})$$
Writing this condition for all source nodes produces the linear system $$ \Phi \lambda = u$$where
$$
\mathbf{\Phi}
=
\begin{bmatrix}
\phi(r_{11}) & \phi(r_{12}) & \cdots & \phi(r_{1N}) \\
\phi(r_{21}) & \phi(r_{22}) & \cdots & \phi(r_{2N}) \\
\vdots & \vdots & \ddots & \vdots \\
\phi(r_{N1}) & \phi(r_{N2}) & \cdots & \phi(r_{NN})
\end{bmatrix}
$$

with $r_{ij} = ||x_i - x_j$, $\mathbf{u}$ is the known nodal field values and $\lambda$ is the vector of unknown coefficients. The system is solved as $$\lambda = \Phi^{-1} \mathbf{u}$$
Once the coefficients are solved, the interpolant can be evaluated at any target location $\mathbf{x}^*$. Hence for a target node, the interpolated value becomes: $$ x(\mathbf{x}^*) = \sum_{j = 1}^N \lambda_j \Phi(||\mathbf{x^*} - \mathbf{x}_j||)$$


Once these coefficients are obtained, the interpolant may be evaluated at any target mesh location to transfer either displacememnts or forces between the fluid and structrual interfaces. 

In aeroealstic coupling applications, compactly supported radial basis functions are often prefered because they produce sparse interpolation matrices and substantially reduce computational cost for large-scale simulations. Among these, compact polynomial basis functons of continuity class $C^0$ represent one of the simplest and computationally efficient formulations. 

A compact polynomail $C^0$ basis function is defined only within  a finite support radius $r_s$, beyond which the function becomes identically zero. A comon form is $$ \Phi(r) = (1 - \frac{r}{r_s})^2 $$ for $r < r_s$ and $\Phi(r) = 0$ for $r > r_s$. 

Because the basis function vanishes outside the support radius, each target node interacts only with the neighbouring source nodes located within a localized region. The compact support produces sparse interpolation operators, which is particuralry advantageous for aeroelastic simulations involving millions of interface degrees of freedom. 

The designation $C^0$ indicates that the basis function itself is continous, although, its first derivative may be discontinous at the edge of the support radius. In pactivce, this means that the interpolated displacement of force field remains continous acorss the interface, while gradents of the field may exhibit milt discontinuities. 

For aeroelastic force-displacement transfer, $C^0$ continuity is often sufficient because the primary objective is stable and physically meaningful communication between solvers rather than reconstruction of highly smooth higher-order derivatives. 

