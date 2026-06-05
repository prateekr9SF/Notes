In a turbulent flow, the presence of a wall causes a number of different effects. For a boundary layer in the usual coordinate system, some of these effects are:

1) Low Reynolds number: The turbulence Reynolds number $Re_L:k^2/(\epsilon \nu)$ tends to zero as the wall is approached. 
2) High shear rate: The highest mean shear rate $\partial<U>/ \partial y$ occurs at the wall
3) Two component turbulence: For small y, $<v^2>$ varies as $y^4$ whereas $<u^2>$ and $<w^2>$ vary as $y^2$, so as the wall is approached, the turbulence tends to the two-component limit
4) Wall-blocking: through the pressure field, the impermeability condition $V=0$ affects the flow up to an integral scale from the wall.


These effects necessitate modifications to the basic $k-\epsilon$ and Reynolds-stress turbulence models. 

The forms of the basic $k-\epsilon$ and Reynolds-stress models have not changed since the 1970s. 

The same is not true for the near-wall treatments. In the late 1980s, detailed DNS data for the viscous near-wall region, which is very difficult to study experimentally, became available. These data showed existing models to be qualitatively incorrect, and let to new and continuing developments. 

## Near wall treatment for $\nu_T$

The original $k-\epsilon$ model of Jones and Launder includes various damping functions to allow the model to be used within the various viscous near-wall region. The turbulent viscosity is given by $$ \nu_T = f_{\mu} C_{\mu} \frac{k^2}{\epsilon}$$
where the damping function $f_{\mu}$ depends on the turbulence Reynolds number according to $$f_{\mu} = exp \bigg( \frac{-2.5}{1 + Re_L/50} \bigg)$$

At the wall $f_\mu$ is small, and it ends to units at large $Re_L$, so that the standard formula for the [[K-Epsilon]] is recovered. 

Rodi and Mnsour 1993 suggested instead the empirical relation: $$ f_{\mu} = 1 - exp(-0.0002y^+ - 0.00065 y^{=2})$$
A tenable view on this approach is that damping function $f_{\nu}$ is devoid of physical justification, and it is used to compensate for incorrect physics in the basic model.  There is no reason to suppose that the above equation is accurate in application to other flows- near a separation or reattachment point, for example. 

Durbin 1991 argued that is is the cross-stream velocity $v$ that is responsible for turbulent transport in a boundary layer flow, and that the appropirate expression for the turbulent viscsity is $$ \nu_T = \tilde{C}_{\nu} \frac{<v^2>k}{\epsilon}$$
where $\tilde{C}_{\mu}$ is a constant. 
## Near wall corrections for $k$ and $\epsilon$



Most proposed model equations for $k$ and $\epsilon$ have the same form as the original suggestions of Jones and Lunder 1972. The equation for $k$, which includes transport by molecular viscosity is $$\frac{\tilde{D}k}{\tilde{D}t} = \nabla \cdot \bigg[ \bigg( \nu + \frac{\nu_t}{\sigma_k} \bigg)  \nabla k \bigg] + \mathcal{P} - \epsilon $$

At the wall, the value for dissipation is $$ \epsilon_0 = \nu \bigg( \frac{\partial ^2 k}{\partial y^2}\bigg)_{y=0} = 2\nu \bigg( \frac{\partial k^{1/2}}{\partial y} \bigg)_{y=0}$$

