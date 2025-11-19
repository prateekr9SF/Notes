## Assumptions

The classical laminated plate theory is an extension of the classical plate theory to composite laminates. 

In the classical laminated plate theory, it is assumed that the Kirchhoff hypothesis holds:

	1) Straight lines perpendicular to the midsurface (i.e., transverse normals) before deformation remain straight after deformation
	2) The transverse normals do not experience elongation
	3) The transverse normals rotate such that they remain perpecdicular to the mid surface after deformation.


The first two assumptions imply that the transverse displacement is independent of the transverse (thickness) coordinate and the transverse normal strain $\epsilon_{zz}$ is zero. The third assumptions results in zero transverse shear strains $\epsilon_{xz}, \epsilon_{yz} = 0$.  

## Displacements and Strains

Consider a plate of total thickness $h$ composed of $N$ orthotropic layers with the principal material coordinates $(x_1^k, x_2^k, x_3^k)$ of the $k^{th}$ lamina oriented at an angle $\theta_k$ to the laminate coordinate $x$. 

Although not necessary, it is convenient to take the $xy-plane$ of the problem in the undeformed mid-plane $\Omega_0$ of the laminate. The z-axis is taken positive downward from the mid-plane.![[Screenshot 2025-11-03 at 1.28.40 PM.png]] The $k^{th}$ layer is located between the points $z = z_k$ and $z = z_{k+1}$ in the thickness direction. 

The total domain $\overline{\Omega_0}$ of the laminate is the tensor product of $\Omega_0 \times (-h/2, h/2)$ 

The boundary of $\overline{\Omega}_0$ consists of top surface $S_t(z = -h/2)$ and bottom surfaces $S_b(z = h/2)$, and the edge $$  \overline{\Gamma} \equiv \Gamma \times (-h/2, h/2) $$
of the laminate. In general $\Gamma$ is a curved surface, with outboard normal $\hat{n} = n_x \hat{e}_x + n_{y} \hat{e}_y$

In formulating the theory, we make certain assumptions:
	1.) The layers are perfectly bonded together.
	2. The material of each layer is linearly elastic and has three planes of material symmetry (orthotropic)
	3. Each layer is of uniform thickness (restriction)
	4. The strains and displacements are small (restriction)
	5. The transverse shear stress on the top and bottom surfaces of the laminate are zero (restriction)


By the Kirchoff assumption, a material point occupying the position $(x,y,z)$ in the undeformed laminate moves to the position $(x+u, y + v, z+w)$ in the deformed laminate, where $(u,v,w)$ are the components of the total displacement vector $u$ along the $(x,y,z)$ coordinates. 

Due to small strain and small displacement assumption, no distinction is made between the material coordinates and spatial coordinates, between the Green strain tensor and infinitesimal strain tensor, and between the second Piola-Kirchoff stress tensor and the Cauchy stress tensor. 

The Kirchhoff hypothesis requires the displacements $(u,v,w)$ to be such that


$$ u(x,y,z,t) = u_0(x,y,t) - z \frac{\partial w_0}{\partial x} $$

$$ v(x,y,z,t) = v_0(x,y,t) - z \frac{\partial w_0}{\partial y} $$
$$ w(x,y,z,t) = w_0(x,y,t) $$

where $(u_0, v_0, w_0)$ are the displacements along the coordinate lines of a material point on the $x-y$ plane. 

![[Screenshot 2025-11-03 at 1.49.13 PM.png]]

Once the midplane displacements $(u_0, v_0,w_0)$ are known, the displacements of any arbitrary point $(x,y,z)$ in the 3-D continuum can be determined using the equations:

$$ u(x,y,z,t) = u_0(x,y,t) - z \frac{\partial w_0}{\partial x} $$

$$ v(x,y,z,t) = v_0(x,y,t) - z \frac{\partial w_0}{\partial y} $$

$$ w(x,y,z,t) = w_0(x,y,t) $$


The strains derived in Classical Laminated Plate Theory are called von Karman strains, and the associated plate theory is termed von Karman plate theory. Note that the transverse strains $(\epsilon_{xz}, \epsilon_{yz}, \gamma_{xy})$ are identically zero in the classical plate theory. 

The first three strains have the form $$ \begin{Bmatrix}
\varepsilon_{xx} \\[4pt]
\varepsilon_{yy} \\[4pt]
\gamma_{xy}
\end{Bmatrix}
=
\begin{Bmatrix}
\varepsilon_{xx}^{(0)} \\[4pt]
\varepsilon_{yy}^{(0)} \\[4pt]
\gamma_{xy}^{(0)}
\end{Bmatrix}
+ 
z
\begin{Bmatrix}
\varepsilon_{xx}^{(1)} \\[4pt]
\varepsilon_{yy}^{(1)} \\[4pt]
\gamma_{xy}^{(1)}
\end{Bmatrix}$$

where $(\varepsilon_{xx}^{(0)}, \varepsilon_{yy}^{(0)}, \gamma_{xy}^{(0)})$  are the membrane strains:

 $$ \begin{Bmatrix}
\varepsilon_{xx}^{(0)} \\[4pt]
\varepsilon_{yy}^{(0)} \\[4pt]
\gamma_{xy}^{(0)}
\end{Bmatrix}
=
\begin{Bmatrix}
\frac{\partial u_0}{\partial x} + \frac{1}{2} \bigg(\frac{\partial w_0}{\partial x} \bigg)^2 \\[4pt]
\frac{\partial v_0}{\partial y} + \frac{1}{2} \bigg(\frac{\partial w_0}{\partial y} \bigg)^2 \\[4pt]
\frac{\partial u_0}{\partial y} + \frac{\partial v_0}{\partial x} + \frac{\partial w_0}{\partial x} \frac{\partial w_0}{\partial y}
\end{Bmatrix}
$$

and $(\varepsilon_{xx}^{(1)}, \varepsilon_{yy}^{(1)}, \gamma_{xy}^{(1)})$  are he flexural (bending) strains, known as curvatures:

 $$ \begin{Bmatrix}
\varepsilon_{xx}^{(1)} \\[4pt]
\varepsilon_{yy}^{(1)} \\[4pt]
\gamma_{xy}^{(1)}
\end{Bmatrix}
=
\begin{Bmatrix}
-\frac{\partial^2 w_0}{\partial x^2}\\[4pt]
-\frac{\partial^2 w_0}{\partial y^2}\\[4pt]
-2\frac{\partial^2 w_0}{\partial x \partial y}
\end{Bmatrix}
$$

Once the displacements $(u_0, v_0, w_0)$ of the mid-plane are known, strains at any point $(x,y,z)$ in the plate can be computed using the equations above. 

Note that from above equations, all strain components vary linearly through the laminate thickness, and they are independent of the material variations through the laminate thickness. For a fixed value of $z$, the strains are non-linear functions of $x$ and $y$. 

### Lamina Constitutive Relations

In the classical laminated plate theory, all three transverse strain components $(\epsilon_{zz}, \epsilon_{xz}, \epsilon_{yz})$ are zero by definiton. For a laminate composed of orthotropic layers, with their $x_1x_2-plane$ oriented arbitrarily with respect to the $xy-plane$ $(x_3 = z)$, the transverse stresses $\sigma_{xz}, \sigma_{yz}$ are also zero. 

Since $\varepsilon_{zz} =0$, the transverse normal stress $\sigma_{zz}$, although not zero identically, does not appear in the virtual work statement and hence in the equations of motion. Consequently, it amounts to neglecting the transverse normal stress. 

Thus, in theory, we have both plane strain and plane stress. 


However, from practical considerations, a thin or moderately thick plate is in a state of plane stress becasue of thickness being small compared to the in-plane dimension. Hence, the plane-stress reduced constitutive relations may be used. 


The linear constitutive relations for the $k^{th}$ orthotropic (piezoelectric) lamina in th eprincipal materal coordinations of a lamina are
$$
\begin{Bmatrix}
\sigma_1 \\[4pt]
\sigma_2 \\[4pt]
\sigma_6
\end{Bmatrix}^{(k)}
=
\begin{bmatrix}
Q_{11} & Q_{12} & 0 \\[4pt]
Q_{12} & Q_{22} & 0 \\[4pt]
0 & 0 & Q_{66}
\end{bmatrix}^{(k)}
\begin{Bmatrix}
\varepsilon_1 - \alpha_1 \Delta T \\[4pt]
\varepsilon_2 - \alpha_2 \Delta T \\[4pt]
\varepsilon_6
\end{Bmatrix}
-
\begin{bmatrix}
0 & 0 & e_{31} \\[4pt]
0 & 0 & e_{32} \\[4pt]
0 & 0 & 0
\end{bmatrix}^{(k)}
\begin{Bmatrix}
\mathcal{E}_1 \\[4pt]
\mathcal{E}_2 \\[4pt]
\mathcal{E}_3
\end{Bmatrix}^{(k)}
$$

where $Q_{ij}^{(k)}$ are the plane stress-reduced stiffnesses and $e_{ij}^{(k)}$ are the piezoelecric moduli of the $k^{th}$ lamina, $(\sigma_i, \epsilon_i, \mathcal{E}_i)$ are the stress, strain and electric field components, respectively, referred to the material coordinate system $(x_1, x_2, x_3)$, $\alpha_1$ and $\alpha_2$ are the coefficients of thermal expansion along the $x_1$ and $x_2$ directions, respectively and $\Delta T$ is the temperature increment from a reference state. 

The coefficient $Q_{ij}^k$ are known in terms of the engineering constants of the $k^{th}$ layer:

$$ Q_{11} = \frac{E_1}{1 - \nu_{12}\nu_{21}}$$
$$ Q_{12} = \frac{\nu_{12}E_2}{1 - \nu_{12}\nu_{21}}$$
$$ Q_{22} = \frac{E_2}{1 - \nu_{12}\nu_{21}}$$
$$ Q_{66} = G_{12}$$
Since the laminate is made of several orthotropic layers, with their material axes oriented arbitrarily with respect to the laminate coordinates, the constitutive equations of each layer must be transformed to the laminate coordinates $(x,y,z)$

