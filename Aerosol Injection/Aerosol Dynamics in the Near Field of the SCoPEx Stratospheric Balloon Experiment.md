TL;DR Golja et a. (2021), JGR Atmospheres

## Main takeaway

The study demonstrates that aerosol particle size distributions in stratospheric wakes depend strongly on injection mass flow rate, coagulation, and turbulent mixing. Accurately modeling near-field aerosol evolution is essential for predicting the properties of aerosols ultimately dispersed into the stratosphere. 

## What did they do ?

The authors developed a 3D computational framework coupling:
	- CFD: Steady RANS with $k-\epsilon$ turbulence modeling in ANSYS Fluent to simulate the SCoPEx balloon's propeller wake. 
	- Aerosol transport: Eulerian advection-diffusion modeling CFD-derived velocity and turbulent diffusivity
	- Aerosol microphysics: Nucleation, condensation, evaporation, and Brownian coagulation for sulfate and calcite aerosols

   The simulations covered a 3 k downstream domain at approximately 20 km altitude. 


## Key findings

- Injection rate strongly controls particle size. Increasing $H_2SO_4$ injection from 0.0001 to 0.1 g/s increased the downstream sulfate-volume mean diameter from approximately 0.006 to 0.1 $\mu m$

- Coagulation dominates downstream growth: Nearly all injected $H_2SO_4$ vapor condenses within 6 m. Subsequent particle growth occurs primarily through coagulation. 

- Particle growth slows with distance: By approximately 1.5 km downstream, coagulation becomes substantially less important because of plume dilution. 

- Injection location has a smaller effect: Changing the injection configuration effects particle size, but mass injection rate has a stronger influence. 

- Wake dynamics determine plume spreading: At 3 km downstream, sulfate and calcite plumes exhibit widths of approximately 93 m and 70 m, respectively. 

- Calcite remains nearly monodisperse at low injection rates: At 0.1 g/s, approximately 99% of calcite mass remains in the original monomer form. 


##  On injection rate and aerosol particle size

Golja et al. demonstrate that increasing the mass injection rate of $H_2SO_4$ vapor produces larger sulfate aerosol particles downstream, primarily higher aerosol concentrations promote coagulation. 

### Quantitative findings

The authors investigated three $H_2SO_4$ injection rates and measured the resulting volume-mean diameter (VMD) at 3 km downstream. 

Increasing the injection rate by a factor of 1,000 increases the downstream VMD by approximately 16.7 times. 

### Why does increasing injection rate increase particle size ? 

The authors identify to distinct stages of aerosol evolution:

- Stage 1: Nucleation and condensation (first ~ 6m): Injected $H_2SO_4$ vapor undergoes nucleation, producing small sulfate particles. Condensation transfers additional vapor mass onto particles.  The authors report that virtually no gas-phase $H_2SO_4$ remains beyond approximately 6 m downstream. 

- Stage 2: Coagulation (beyond ~ 6m):  Once the vapor has condensed, particle growth occurs primarily through collisions and coagulation. 


The basic process is: $$Particle_1 + Particle_2 \rightarrow Larger-Particle$$
A higher injection rate produces greater particle concentrations, increasing the frequency of collisions. 

For Brownian coagulation, the collision rate between particle populations $i$ and $j$ scales as $$R_{ij} = K_{ij}n_in_j$$
where $K_{ij}$$ is the coagulation kernel and $n_i, n_j$ are particle number concentrations. 

### Why does particle growth eventually slow ? 

The authors observe that particle growth slows significantly beyond approximately 1,500 m downstream. 

As the plume spreads through turbulent mixing:
	- Aerosol number concentrations decrease. 
	- Particle collisions become less frequent. 
	- Coagulation becomes progressively less effective

Consequently, simply allowing the plume to travel farther does not necessarily produce substantially larger particles. 
	
### An important distinction: sulfate vs. calcite

The authors also find that increasing injection rate promotes coagulation of solid calcite aerosols. 

However, the desired outcome differs:

- Sulfate: Coagulation helps initially small particles grow toward radiatively useful sizes. 
- Calcite: Coagulation produces aggregates, whereas maintaining the original monomer size is preferred. 

At a calcite injection rate of 0.1 g/s, approximately 99% of the mass remains in monomer form. Increasing injection rates to 10-100 g/s promotes larger aggregates. 


## Particle transport

Golja et al. (2021) simulated aerosol transport using three-dimensional Eulerain advection-diffusion model, driven by velocity and turbulent viscosity fields obtained by steady-state CFD simulations. 

Importantly, the authors did not track individual aerosol particles. Instead, they transported aerosol concentrations through a computational grid while simultansouly calculating changes in the particle size distribution due to the microphysical processes. 


The methodology consists of three coupled components:

- Step 1: CFD simulation
- Step2: Eulerian aerosol transport
- Step3: Aerosol microphysics

The propellers generate localized regions of increased velocity and turbulent mixing. The wake gradually spreads and weakens downstream. 

These CFD fields are then treated as time-invariant inputs to the aerosol transport model. 

The transport model evolves aerosol concentration within each computational cell. A representative advection-diffusion equation is: $$ \frac{\partial C}{\partial t} + \nabla \cdot (uC) = \nabla \cdot (K_t, \nabla C) +S  $$
where $C$ is the aerosol concentration, $u$ is the CFD-derived fluid velocity, $K_t$ is the turbulent diffusion coefficient and $S$ is the source term representing injection and , when applicable, microphysical changes. 

The authors obtain turbulent diffusion coefficients from CFD turbulent viscosity using a turbulent Schmidt number of 0.7: $$K_t = \frac{\nu_t}{S c_t} $$
where $\nu_t$ is the kinematic turbulent viscosity and $S_{c_t}$:0.7.

This allows the model to represent turbulent mixing without resolving instantaneous turbulent eddies. 

The velocity and diffusion fields are interpolated from the unstructured CFD mesh onto the aerosol transport grid using Delaunay triangulation and linear interpolation. 

## Bottom line

The paper's particle transport method is best understood as a CFD-driven, Eulerian advection calculation coupled to sectional aerosol microphysics. 


The CFD determines how the plume moves and dilutes. The microphysics determines how aerosol particles form, grow, and coagulate as their concentrations evolve. 


The authors therefore predict both the three-dimensional spatial distribution of aerosols and their downstream particle size distributions, without explicitly integrating individual particle trajectories. 



