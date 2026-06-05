The $k-\epsilon$ model belongs to the class of two-equation models, in which trasnport equations are solved for two turbulence quantities: $k$ and $\epsilon$. 

Form these two quantities can be formed a length-scale $L=k^{3/2}\epsilon$ , a timescale $\tau = k/\epsilon$  and a quantity of dimension $\nu_T (k^2/\epsilon)$


As a consequence, two-equation models can be complete-flow dependent specifications such as $l_m(\mathbf{x})$ are not required. 

In addition to the turbulent viscosoty hypothesis, the $k-\epsilon$ model consists of:

1) the model transport equation for $k$
2) the model transport equation for $\epsilon$ and
3) the specification of turbulent viscosity as$$ \nu_t = C_{\mu}k^2/\epsilon$$ where $C_{\mu}$ is one of the five constant. 

### Model equation for $k$

The model transport equation for $k$ is: $$ \frac{\overline{D}k}{\overline{D}t} = \frac{\partial k}{\partial t} + <\mathbf{U}>\cdot \nabla k$$
or alternatively as  $$\frac{\overline{D}k}{\overline{D}t} = -\nabla \cdot \tilde{\mathbf{T}} + \mathcal{P} - \epsilon $$
 where the flux $\tilde{\mathbf{T}}$ is $$\tilde{\mathbf{T}} = \frac{1}{2} < u_iu_ju_j> + <u_i \tilde{p}>/\rho - 2 \nu <u_js_{ij}>$$
 In the equation above, $\epsilon$ and $\nabla \cdot \tilde{\mathbf{T}}$ are unknown and in order to obtain a closed set of model equation, these terms must be modelled. That is, *closure approximations* that model the unknowns in terms of knowns are required. 
At high Reynolds number, the dissipation rate $\epsilon$ scales as $u_0^3/l_0$ where $u_0$ and $l_0$ are the velocity scale and length scale of the energy-containing motions.

Consequently, it is reasonable to model $\epsilon$ as $$ \epsilon = C_D k^{3/2} / l_m$$ where $C_D$ is a model constant. 


The remaining unknown in the turbulent-kinetic energy equation above is the energy flux $\tilde{\mathbf{T}}$ , which is modeled with the gradient-difusion hypothesis: $$ \tilde{\mathbf{T}} = - \frac{\nu_T}{\sigma_k} \nabla k$$

where the *turbulent Prandtl number* for kinetic energy is generally taken to be $\sigma_k = 1.0$. 

Physically, the above equation asserts that due to velocity and pressure fluctuations, there is a flux of $k$ down the gradient of $k$.  Mathematically, the terms ensures that the resulting modle transport equation for $k$ yields smooth solutions and that a boundary condition can be omposed on $k$ everywhere on the boundary of the solution domain. 

In summary, the one-equation model based on $k$ consists of the model transport equation $$\frac{\tilde{D}k}{\tilde{D}t} = \nabla \cdot \bigg( \frac{\nu_T}{\sigma_k} \nabla k \bigg) + \mathcal{P} - \epsilon $$
with $\nu_T = ck^{1/2}l_m$ and $\epsilon = C_D k^{3/2}/l_m$
, together with the turbulence-viscosity hypothesis and the specification of $l_m$.  However, a major drawback of this formulation is that the length scale $l_m(\mathbf{x})$ needs to be specified. 


