
A body force is a force that acts on every infinitesimal portion of a material throughout its entire volume. Unlike surface forces, which are applied only on the boundary of a body (such as pressure acting on a surface), body forces originate from fields that penetrate the material itself. 

A common example is gravity: every small element of material experiences a force proportional to its mass, so the force is distributed continuously throughout the body rather than applied at a specific point or surface. 

In this sense, a body force represents the effect of an external field such as gravitational, electromagnetic, or inertial fields acting on the material, causing each differential volume element inside the body to experience a force proportional to its density and the field strength. 

For a single C3D4 element ( a four-node linear tetrahedron), the basic element body-force equation is: $$f_e^b = \int_{\Omega_e} N^T b d \Omega$$
where $f_e^b$ is the element equivalent nodal force vector due to body force, $\Omega_e$ is the volume of the tetrahedral element, $b$ is the body force per unit volume (gravity) and $N$ is the shape function matrix of the C3D4 element. 

For a 3D element, the body force is: $$ b = [g_x g_y g_z] $$

For gravity, we have $b = \rho \vec{g}$

For a linear tetrahedron with constant density and constant gravity, $b$ is constant over the element: $$f_e^b = \bigg(\int_{\omega_e}N^T d\Omega \bigg)b$$
For a 4-node linear tetrahedron we have: $$\int_{\omega_e} N_i d \Omega = \frac{V_e}{4}
$$
where $V_e$ is the volume of the element. 

Hence the element-equivalent body force simplifies to: $$f_e^b = \frac{V_e}{4}\vec{b}$$
where $\vec{b}$ is the nodal body force vector for the element ( three components per node): $$\vec{b} = [b_x, b_y, b_z, b_x, b_y, b_z, b_x, b_y, b_z ]^T$$
For gravity specifically, we have $$\vec{b} = \rho[0, 0, -g, 0, 0, -g, 0, 0, -g ]^T$$

# Gravity and topology optimization

In the case of local element density and material density (say Aluminum), the density used in the gravity body forces becomes the effective element density, obtained by scaling the solid aluminum density by the filtered physical density of the element.  Hence the element-wise local mass density is: $$\rho_e = \rho_{phys,e}\rho_{Al}$$
Making the body force per element as: $$b_e = \rho_e g$$
Note: For stiffness, we often use SIMP penalization like $E_e \approx \rho_{phys,e}^p$ , but for mass or gravity loads, it is very common to use a linear interpolation $$\rho_e = \rho_{phys_e}\rho_{Al}$$


