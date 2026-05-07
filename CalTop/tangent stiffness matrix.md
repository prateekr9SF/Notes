In geometrically nonlinear finite element analysis, stiffness is not a fixed property of the structure, it depends on the current configuration of the geometry. This is fundamentally different from linear FEA, where stiffness is computed once from the undeformed case. 

In non-linear FEA, as the structure deforms, both the way strains are computed and the way forces are transmitted through the structure change, which directly alters the stiffness. 

To see this mathematically, recall that internal forces are given by $$ F_{int}(u) = \int){\Omega (u)} B^T(u) \sigma(u) d\Omega $$
where the domain $\Omega(u)$, the strain-displacement matrix $B(u)$, and the stress $\sigma(u)$ all depend on the current displacement.  The tangent stiffness matrix is obtained by differentiating this with respect to displacement: $$K_T = \frac{\partial F_{int}}{\partial u}$$. Because $F_{int}$ depends on geometry, the stiffness matrix inherently becomes configuration-dependent. 

One source of this dependence is the nonlinear strain-displacement relationship. In large deformation theory, strain is not simply $\epsilon = Bu$, but instead includes higher-order terms. For example, the Green-Lagrange strain tensor is $$ \epsilon = \frac{1}{2} (\nabla u + (\nabla u^T) + (\nabla u)^T \nabla u .$$
The quadratic terms $(\nabla u)^T \nabla u$ means that strain grown non-linearly with displacement. As a result, even if the material law is linear, the mapping from displacement to stress changes with deformation, which alters the effective stiffness. 

A second and equally important effect is geometry stiffness, which arises from the current stress state in the structure. When a structure is already under load, that stress modifies how it responds to additional deformation. 

The tangent stiffness can be decomposed as $$K_T  =K_{material} + K_{stiffness}$$.  The material stiffness $K_{material}$ comes from constitutive law, while the geometric stiffness $K_{geometric}$ depends on the current stresses. For example, in a simplified form, geometric stiffness contributions look like $$ K_{geometric} ~ \int_{\Omega} G^T \sigma G d \Omega,$$ where $G$ relates to displacement gradients. This term captures effects such as stress stiffening and buckling. 

Physically, this means that the structure can either stiffen or soften on its deformed state. 

A classic example is a cable: when it is slack, it has very low stiffness, but when it is stretched and tension develops, it becomes much stiffer. Mathematically, the tension contributes to $K_{geometric}$, increasing the overall stiffness. Conversely, compressive stresses can reduce stiffness and lead to instability [[Buckling]] where $K_T$ becomes singular. 

Another way to interpret this is through energy. The stiffness matrix is the second derivative of the total potential energy $\Pi(u)$: $$K_T = \frac{\partial ^2 \Pi}{\partial u^2}$$. As the geometry changes, the energy landscape itself changes- curvature of the energy surface evolve so the stiffness, which represents that curvature, also changes. 

In elasticity, as the aerodynamic loads deform the wing, the geometry changes (twist, bending, camber), which alters both the strain distribution and the stress state. This, in turn, modifies the tangent stiffness matrix at every Newton iteration. Therefore, each iteration solves a different linearized problem, reflecting the updated structural configuration. 

