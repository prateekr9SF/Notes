
RANS-initialized LES is a physically appropriate approach for investigating all four phenomena. In fact, it offers a computationally attractive pathway for connecting high-fidelity aircraft near-wake simulations with intermediate- and far-wake plume evolution without performing LES around the entire aircraft. 

However, initializing LES with a converged RANS velocity field alone is insufficient. The ability to capture there phenomena depends on the computational domain, mesh resolution, atmospheric stratification, initial perturbations and subgrid-scale modeling. 


## Physical phenomena resolved by RANS-initialized LES

- Crow instability growth $\rightarrow$ RANS NO $\rightarrow$ LES Yes
- Vortex reconnection $\rightarrow$ No explicitly $\rightarrow$ LES Yes, resolution dependent
- Post-collapse turbulent dispersion $\rightarrow$ RANS Modeled $\rightarrow$ LES Large scales resolved
- Vertical curtain formation $\rightarrow$ RANS Not guaranteed $\rightarrow$ LES possible with appropriate atmospheric modeling
- Aerosol turbulent mixing $\rightarrow$ RANS Modeled $\rightarrow$ LES Partially resolved
- Atmospheric stratification effects $\rightarrow$ Can be modeled $\rightarrow$ LES can be resolved at relevant scales

The distinction is that LES resolves the large-scale unsteady motions responsible for vortex instability and breakup, while modeling the smaller, unresolved turbulent scales. 

## Crow instability growth

The crow instability is a long-wavelength instability of a counter-rotating vortex pair. Since LES resolved large-scale unsteady motions, it is particularly well suited to capturing its development. 

The characteristic wavelength of the Crow instability is approximately $$ \lambda_{Crow} \approx 8.6 b_0$$ where $b_0$ is the separation between the vortex cores. This is a classical estimate for an idealized vortex pair. 

For example, using the NASA CRM wingspan of approximately 62.9 m gives $$b_0 \approx 49.4 m$$. The LES domain must accomodate this wavelength, preferable several wavelengths, to avoid artificially constraining instability growth. 

A perfectly symmetric, unperturbed RANS initialization may suppress or delay instability development. Physically representative atmospheric turbulence or prescribed initial perturbations should therefore be introduced. 

## Vortex reconnection

LES can capture the large-scale vortex reconnection associated with the nonlinear development of the Crow instability. 

![[Screenshot 2026-12-15 at 2.25.36 PM.png]]

The governing incompressible, constant-density vorticity transport equation is $$ \frac{D \omega}{Dt} = (\omega \cdot \nabla)u + \nu \nabla^2 \omega$$
where the first term defines the vortex stretching and tilting and the second governs the viscous diffusion. 

LES introduces additional subgrid-scale contributions to this equation. 

The resolved velocity field can capture vortex stretching, tilting, deformation and large-scale reconnection. However, the detailed physics of reconnection at the smallest dissipative scales may remain unresolved. 

The primary requirements are adequare vortex core resolution, low numerical dissipation and an appropriate subgrid-scale turbulence model. 

### Post-collapse turbulent dispersion

This is arguable where LES provides the greatest advantage over steady RANS for our aerol plume research. 

Following vortex collapse the wake contains a wide range of turbulent length scales. 

![[Screenshot 2026-12-15 at 2.31.17 PM.png]]

For aerosol transport, the filtered concentration equation can be written as $$\frac{\partial \overline{C}}{\partial t}  = \overline{u} \cdot \nabla \overline{C} = \nabla \cdot [(D_m + D_{SGS}\nabla \overline{C})] + \overline{S}_c$$
where $\overline{C}$ is the filtered aerosol concentration, $\overline{u}$i s the resolved LES velocity field, $D_m$ is the molecular or Brownian diffusivity, as appropriate, $D_{SGS}$ is the subgrid turbulent diffusivity and $\overline{S}_C$ is the aerosol source term. 

The principal difference from our current approach in Strato Plume si that particles would experience a dynamically evolving turbulent velocity field rathern than a frozen RANS velocity field. 

## Vertical curtain formation

LES can potentially capture the vertical curtain discussed by McLean. However, this requires particular attention to atmospheric stratification. ![[Screenshot 2026-12-15 at 2.37.52 PM.png]]

The atmospheric stability is characterized by the Brunt-Vaisala frequency, $$N^2 = \frac{g}{\theta} \frac{d \theta}{dz}$$ where $\theta$ is the potential temperature. For a dry atmosphere, $$ \theta = T \bigg(\frac{p_{ref}}{p} \bigg)^{R/c_p}$$. The atmospheric stability can be related to the vortex dynamics through a vortex Froude number $$Fr_v = \frac{w_0}{Nb_0}$$ where $$w_0 = \frac{\Gamma_0}{2 \pi b_0}$$ is the characteristic initial vortex descent velocity. 

We have the following cases:

- $Fr_v >> 1$ : Vortex dynamics dominate buoyancy effects
- $Fr_v \sim 1$ : Strong interaction between buoyancy and vortex dynamics
- $Fr_v << 1$ : Stratification strongly influences wake evolution

Stable stratification can oppose wake descent, generate secondary vorticity through baroclinic effects and modify the redistribution of fluid outside the descending oval. 

For our stratospheric application, one should therefore use a stratified LES rathern than a homogeneous neutrally stratified LES. 

Note that McLean's curtain is a proposed mean-flow structure. its formation and the fraction of injected aerosols transported into it would be research outcomes, not assumptions imposed on the simulation. 

## Preliminary LES domain sizing for NASA CRM

Rather than performing LES over the entire 4 km aircraft-fixed computational domain, we could perform a temporally evolving wake LES in a reference frame moving with the ambient flow. 

A cross-sectional RANS wake solution could be extruded in the streamwise direction to initialize a three-dimensional LES domain. 

The advantage of this temporal LES approach is that aircraft freestream velocity of approximately 250 m/s need to be explicitly advected through the entire computational domain. This permits a potentially much larger timestep in an appropriate low-Mach wake solver. 

The vertical domain would need to accomodate the anticipated wake descent, curtain formation and subsequent vertical dispersion without boundary interactions. 

## Where should the RANS-to-LES transition occur ?

Once could consider initializing the LES after the primary vortex sheet roll-up is substantially complete, but before significant vortex decay or instability growth. 