
## Objective

Investigate whether directly injecting sulfuric acid ($H_2SO_4$) vapor from aircraft can produce sulfate aerosols with more favorable particle sizes and greater radiative efficiency than conventional $SO_2$

## Key findings

1) Direct $H_{2}{SO_4}$ injection is more efficient than $SO_2$ injection. $SO_2$ oxidizes slowly, allowing sulfuric acid to condense on the existing particles and produce excessiely large aerosols. Direct $H_2SO_4$ injection rapidly forms particles within the aircraft plume, providing better control over their size. 

2) Particle size is primarily controlled by injection rate and plume dilution. The resulting aerosol size distribution is highly sensitive to sulfur emission rate and plume dilution rate, but relatively insensitive to nucleation and condensation coefficients. Most $H_2SO_4$ vapor nucleates or condenses within seconds. 

3) Optimal particle radius is approximately 150 nm. Larger particles scatter less sunlight per unit mass and experience faster gravitational settling, reducing their effectiveness and stratospheric residence time. 

4) $H_2SO_4$ injection requires 50-60% less sulfur than $SO_2$ injection to achieve a radiative forcing of approximately $-4 W/m^2$. This corresponds to approximately 35% less total material transported to the stratosphere when comparing $H_2SO_4$ and $SO_2$

5) Lower stratospheric aerosol burden: For equivalent radiative forcing, direct $H_2SO_4$ injection produces approximately 40% less stratospheric sulfate mass, potentially reducing stratospheric heating. 

6) Ozone depletion remains a concern: Although direct $H_2SO_4$ injection reduces sulfate mass loading, the aerosol surface area density remains approximately comparable for equivalent radiative forcing. Consequently, heterogeneous chemical reactions that contribute to ozone depletion may remain significant. 

## Numerical method

The authors employ a two-stage modeling approach:

- Stage 1: Aircraft plume microphysics: An expanding-parcel aerosol microphysics model simulates $H_2SO_4$ nucleation, condensation, coagulation, and plume dilution. Simulations continue for approximately 2 day after injection. 
- Stage 2: Global stratospheric aerosol evolution: The resulting particle size distributions are supplied to the AER two-dimensional aerosol model, which simulates stratospheric aerosol evolution over 10 years until steady state.  

## Main takeaway

Direct injection of condensable $H_2SO_4$ vapor could substantially improve the efficiency of stratospheric aerosol injection by controlling particle formation within the aircraft plume. 

The most consequential finding is that sulfur emission rate and plume dilution govern the resulting particle size distribution, making near-field plume dynamics critical to aerosol formation and radiative effectiveness. 

## Numerical method

Pierce et al. use a two stage aerosol modeling framework to predict how directly injected $H_2SO_4$ vapor forms sulfate particles in an aircraft plume and how those particles subsequently evolve in the stratosphere. 

An important distinction is that the authors do not solve the 3D navier-Stokes equations to simulate the aircraft wake. Instead, they represent the aircraft plume as an expanding air parcel, with aerosol microphysics governing particle formation and growth. 

Overall computational framework:

1) Stage 1: Aircraft plume model
2) Stage 2: AER global 2D aerosol model

## Stage 1: Aircraft plume microphysics

The authors model an expanding parcel of air containing injected sulfuric acid vapor

The plume model accounts for four processes:

1) Nucleation: Formation of new sulfate particles from $H_2SO_4$ vapor
2) Condensation: Growth of particles through vapor deposition
3) Coagulation: Collisions and merging of existing particles
4) Dilution: Mixing of the plume with surrounding stratospheric air. 


### Why is dilution important ?

As the plume expands, aerosol number concentration decreases. This reduces the frequency of particle collision and consequently slows coagulation.

The authors show in Fig.2 that particle size distributions are primarily controlled by the combination of:
	- Sulfur mass emitted per unit flight distance
	- Plume dilution rate

They investigate sulfur emission rates of 3 and 30 kg-S/km under different dilution assumptions.

Interestingly, changing nucleation and condensation coefficients over large ranges has relatively little influence on the final particle size distribution. 

This occurs because $H_2SO_4$ vapor nucleates or condenses within seconds of injection, after which coagulation rapidly modifies the initial particle population. 

### Coagulation modeling

Coagulation iis especially importnat because it controls how quickly newly formed particles merge into larger particles. 


