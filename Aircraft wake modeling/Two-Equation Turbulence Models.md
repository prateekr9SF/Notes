
Both one and two-equation turbulence models retain the Boussinesq eddy-viscosity approximations but differ in one important aspect: One equation models based on the turbulent kinetic energy equation are incomplete as they relate the turbulence length scale to some typical flow dimension. 

By contrast, two-equation models and one-equations models based on an equation for the eddy viscosity automatically provide the turbulence length scale based on the eddy viscosity automatically provide the turbulence length scale and are thus complete. 

The question arises on how do we compute the turbulence kinetic energy ? 

We take the trace of the Reynolds-stress tensor, which yields the following: $$\tau_{ii} = \overline{u_i' u_i'} = -2k$$

Thus the trace of the Reynolds stress tensor is proportional to the kinetic energy of the turbulent fluctuations per unit volume. The quantity $k$ should strictly be referred to as specific turbulent kinetic energy but is often just called turbulent kinetic energy. 

By using trace of the Reynolds-stress tensor, a transport equation for $k$ can be derived. Based on the formulation by Menter 1994, we have the transport equation:

$$ \frac{\partial (\rho k)}{\partial t} + \frac{\partial{(\rho u_j k)}}{\partial x_j} = \tilde{P} - \beta^* \rho \omega k + \frac{\partial}{\partial x_j}\bigg[ (\mu + \sigma_k \mu_t) \frac{\partial k}{\partial x_j} \bigg]$$


Here the first term $\frac{\partial (\rho k)}{\partial t}$ represents the temporal change in turbulent kinetic energy at a fixed location. For a steady RANS simulation, this term is zero because the computed wake is statistically steady. Therefore, the turbulence level at every point remains constant in time. 

The term $\frac{\partial (\rho u_j k)}{\partial x_j}$ represents the transport of turbulent kinetic energy by the mean flow. This signifies that the wake itself is not stationary, it is carried downstream with the wake.  Immediately behind the wing, high turbulence exists in the shear layer, within the vortex cores, near the flap edges and behind the fuselage. 

As the aircraft moves forward, these turbulent structures are convected downstream. Hence, this terms governs the downstream transport of turbulence throughout the wake. 

The production term $$P = \tau_{ij} \frac{\partial u_i}{\partial x_j}$$ is the source of the turbulent kinetic energy. It converts the mean-flow kinetic energy into turbulence. Production depends on velocity gradients. For instance, Large gradient imply strong shear and strong shear generates turbulence. 

In the case of wake vortex, the wing tip vortex contains large velocity gradients, intense rotational motion and concentrated vorticity. However, high vorticity does not necessarily imply high turbulence production. Instead, production depends on the strain rate and not on rigid body rotation.  Consequently, the largest values of $P$ are often found around the perimeter of the vortex core rather than at its center. 

The term $- \beta^* \rho \omega k$ removes turbulent kinetic energy. Physical interpretation: Large eddies $\rightarrow$ smaller eddies $\rightarrow$ very small eddies $\rightarrow$ heat

The SST model represents the net effect of this cascade using the specific dissipation rate $\omega$. 

As the wake convects downstream, turbulence gradually decays. The coherent vortices lose energy. Eventually, the wake broadens, the vortex cores weaken, and the turbulence intensity decreases. The dissipation term controls this decay. 

The last tem $$ \frac{\partial}{\partial x_j} \bigg[ (\mu + \sigma_k \mu_t) \frac{\partial k}{\partial x_j} \bigg]$$
redistributes turbulence. There are two underlying mechanisms:

1) Molecular diffusion via $\mu$. This contribution is usually negligible for aircraft Reynolds numbers. 
2) Turbulent diffusion via $\sigma_k \mu_t$ which is much larger. 

For an aircraft wake, initially the wake consists of narrow regions of high turbulence. As the wake develops, turbulent diffusion spreads this energy outward, causing the wake to broaden. This mechanism contributes significantly to the thickening of the wake behind the aircraft. 

##  Numerical solution

The T.K.E is obtained by numerically solving the discretized transport equation using the finite-volume method. At the beginning of each nonlinear iteration, the solver possesses estimates of the mean flow variables, including density, velocity, pressure, temperature, turbulent kinetic energy and specific dissipation rate $\omega$ from previous iteration. 

These variables are first used to reconstruct the velocity gradients within each control volume from the neighboring cells. The local strain-rate tensor is evaluation as: $$ S_{ij} = \frac{1}{2} \big(\frac{\partial u_i}{\partial x_j} + \frac{\partial u_j}{\partial x_i} \big)$$
which quantifies the rate at which fluid elements deform under the action of the mean flow. The magnitude of the strain rate is then computed as

$$
S=\sqrt{2S_{ij}S_{ij}},  
$$

and is used together with the turbulent eddy viscosity to evaluate the production of turbulent kinetic energy.  In the SST turbulence model, the production term is given by 
$$
\tau_{ij}  
\frac{\partial u_i}{\partial x_j},  
$$
where the Reynolds stress tensor is modeled using the Boussinesq approximation. To improve numerical stability and avoid excessive turbulence generation in stagnation regions and flows subjected to strong adverse pressure gradients, the production term is further limited according to the SST production limiter.  The dissipation term is evaluated directly from the local values of $k$, $\omega$, and density, while the diffusion term is constructed by computing the spatial gradients of $k$ and evaluating the corresponding molecular and turbulent diffusive fluxes across each control volume face. Similarly the convective transport term is obtained from the mass flux through each face using an upwind numerical flux scheme. 

Consequently, the momentum and turbulence equations are strongly coupled and solved repeatedly until the residuals of all governing equations are driven to zero. 


The accuracy of the turbulent kinetic energy transport is strongly influenced by the spatial discretization employed in the numerical solution. Although the governing equation remain unchanged, a coarse computational mesh reduces the accuracy with which the velocity gradients and T.K.E gradients are reconstructed within each control volume. 

Since the production term is directly proportional to the local velocity gradients though strain-rate tensor, insufficient spatial resolution can significantly under-predict turbulence production in region os strong shear, such as boundary layers, trailing edge shear layers, and the periphery of wing-tip vortices. 

Likewise, inaccurate reconstruction of the turbulent kinetic energy gradients leads to errors in the evaluation of the diffusive transport, artificially increasing the numerical diffusion and causing excessive spreading of turbulent kinetic energy. The combined effects is an inaccurate balance between production, convection, diffusion and dissipation, resulting in a turbulence field that may exhibit delayed growth, premature decay, or excessive smearing. 




[[K-Epsilon]]

[[K-Omega]]



