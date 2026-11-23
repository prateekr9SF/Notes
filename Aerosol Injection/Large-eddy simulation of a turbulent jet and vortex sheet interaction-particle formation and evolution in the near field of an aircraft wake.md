## Author

Paoli et al. 

## Central finding

The turbulent mixing history of individual fluid particles strongly influences aerosol nucleation, growth, and contrail formation. Using a single mean plume trajectory can produce substantially different aerosol predictions compared with resolving the thermodynamic histories of thousands of trajectories.

## Numerical method

The authors use a two-stage computational approach:

 - 3D compressible LES for aircraft exhaust jet interacting with a wing generated vortex sheet
 - Lagrangian fluid-parcel tracking to extract instantaneous temperature and dilution histories for 25,000 trajectories.
 - Offline aerosol microphysics:  Nucleation, condensation, coagulation, soot activation, and ice formation. 

The LES uses approximately 85 million grid points, with a sixth-order finite-difference scheme, third order Runge-Kutta integration, and a filtered structure-function subgrid-scale model. 

The authors initially track 250,000 fluid tracers and extract 25,000 trajectories for detailed microphysics over approximately 7 seconds. The flow initialization used wind-tunnel wake measurements rather than an idealized vortex pair. 


| Parameter | Value |
|---|---|
| Flow solver | 3D compressible LES |
| Grid points | Approximately 8.5 million |
| Spatial discretization | Sixth-order compact finite differences |
| Temporal integration | Third-order Runge–Kutta |
| SGS model | Filtered structure-function model |
| Initial Lagrangian tracers | 250,000 |
| Trajectories used for microphysics | 25,000 |
| Simulation duration | Approximately 7 s |
| Ambient temperature | 220 K |
| Initial exhaust temperature | 440 K |
| Initial jet excess velocity | 85 m/s and 240 m/s |
| Jet Mach numbers | 0.2 and 0.6 |
| Full-scale aircraft wingspan | Approximately 50 m |


## Lagrangian particle transport

The fluid tracers are modeled as inertia-free particles: $$\frac{dx_p}{dt} = u_p$$ Their velocities and thermodynamic histories are extracted from the LES: $$u_p(t) = \tilde{u}(x_p,t)$$ $$ T_p(t) = \tilde{T}(x_p,t)$$ $$Z_p(t) = \tilde{Z}(x_p,t)$$

where $x_p$ is the position of a fluid parcel, $u_p$ is its local velocity, $T_p$ is its temperature, and $Z_p$ represents its exhaust dilution history. 

These histories are subsequently used to solve the aerosol microphysics independently along each trajectory. 

## Key quantitative findings


| Metric | Result | Interpretation |
|---|---|---|
| Peak volatile particle concentration | 40% difference | Mean trajectory versus 25,000 resolved trajectories |
| Ice particle abundance | 3 times higher | Resolved trajectories compared with mean dilution |
| Contrail formation time | Approximately 0.4 s | Using resolved trajectories |
| Contrail formation time | Approximately 1 s | Using a single mean trajectory |
| Particle emission index sensitivity | Up to 3 times higher | PEI for particles larger than 7 nm when jet Mach decreases from 0.6 to 0.2 |
| Particle size distribution | Shift up to 6 nm | Lower jet Mach number produces larger particle diameters at a concentration of 1 particle/cm³ |


The key result is that averaging the turbulent thermodynamic histories before calculating aerosol microphysics does not reproduce the same results as averaging the microphysical predictions obtained from individual trajectories. 

The difference arises because nucleation, condensation, coagulation, and freezing are nonlinear processes. 

## Effect of fuel sulfur content on particle formation

The authors investigate four fuel sulfur contents (FSC), assuming a sulfur-to-sulfuric-acid conversion efficiency of 2.5%.  

The Volatile particle size distribution is 


| Fuel sulfur content (ppm) | Diameter at maximum number concentration (nm) |
|---|---:|
| 100 | 4 |
| 400 | 7 |
| 1000 | 11 |
| 3000 | 18 |


## Physical interpretation

Higher fuel sulfur content increases the availability of sulfuric acid, promoting volatile particle nucleation and growth. 

At lower sulfur contents, scavenging by activated soot and ice particles removes much of the smaller volatile particle population. 

At higher sulfur contents, enhanced nucleation allows a small-particle model to remain visible despite scavenging. 

## Effect of turbulent mixing on aerosol evolution

The authors compare two approaches to modeling plume dilution. 

Case1: Mean trajectory

- A single trajectory is constructed using the mean temperature and dilution histories of 25,000 fluid parcels. The aerosol microphysics model is then evaluated along this average trajectory. 

Case2: Resolved trajectories

- The microphysics model is evaluated independently along all 25,000 trajectories. The resulting aerosol properties are subsequently averaged. 

### Comparison

| Property | Mean trajectory | Resolved trajectories |
|---|---|---|
| Temperature fluctuations | Smoothed through averaging | Individual histories retained |
| Dilution fluctuations | Smoothed through averaging | Individual histories retained |
| Small-particle nucleation mode | Hardly visible | Clearly present |
| Contrail formation | Approximately 1 s | Approximately 0.4 s |
| Ice particle abundance | Lower | Approximately 3 times higher |
| Water vapor pressure in comparison | Lower | Approximately 2 times higher |
| Peak volatile particle concentration | Differs from resolved case | Approximately 40% difference between approaches |

### Why does this happen ?
- Two competing physical processes govern aerosol evolution. 

Rapid cooling:
- Entrainment of cold ambient air decreases plume temperature
- Cooling promotes supersaturation and particle nucleation
- Condensation and coagulation can subsequently increase particle size

Dilution
- Mixing reduces the concentration of condensable species
- Reduced vapor availability can limit subsequent particle growth.
- Local temperature and water vapor histories therefore determine particle evolution

The combination of these processes produces substantial spatial heterogeneity in particle size distributions. 


## Main conclusions

- Turbulent jet-vortex-sheet interactions create strongly heterogeneous temperature and dilution fields within the aircraft exhaust plume
- These local thermodynamic variations substantially influence aerosol nucleation, condensation, coagulation, and contrail formation. 
- A single mean trajectory cannot adequately reproduce the nonlinear effects of turbulent fluctuations on aerosol microphysics
- Fuel sulfur content strongly influences volatile particle size distributions and particle formation.
- Exhaust jet velocity affects mixing intensity, plume cooling and aerosol size distributions. 
- Detailed Lagrangian thermodynamic histories provide a more physically representative basis for predicting near-field aerosol evolution. 

## Overall takeaway

Averaging temperature and dilution histories before solving aerosol microphysics is not equivalent to solving microphysics along individual turbulent trajectories and then averaging the results. 

The paper demonstrates that resolving the spatial and temporal variability of plume thermodynamic conditions is important for accurately predicting aerosol particle formation, growth, and contrail evolution in the near field of an aircraft. 


## Deep dive: Single mean vs. individual trajectories

The authors use the same LES flow field and the same aerosol microphysical model, but apply the microphysics in two different ways. 

### Case1: Single mean trajectory

First, they extract 25,000 Lagrangian fluid-parcel trajectories from the LES

Each trajectory has its own temperature and dilution history: $$ T_p(t), Z_p(t)$$
They then construct a mean thermodynamic history: $$\overline{T}(t) = \frac{1}{N} \sum_{p=1}^{N} T_p(t)$$ and $$ \overline{Z}(t) = \sum_{p=1}^{N} Z_p(t)$$
where $N:25,000$. 

The aerosol microphysics model is evaluated only once using these averaged histories. 


### Case2: Individual trajectories

Instead of averaging the thermodynamic histories first, the authors solve the aerosol microphysics independently along all 25,000 trajectories. 

Each parcel experiences its own cooling, dilution, and aerosol evolution. 

The resulting aerosol distributions are then averaged. 

## Why do the two approaches produce different results ? 

Mathematically, the problem is that aerosol microphysics is nonlinear. 

Let $\mathcal{M}$ represent the microphysics model, which maps the thermodynamic history into a particle size distribution. 

The mean-trajectory approach calculates $$N_k^{(1)}(t) = \mathcal{M}_k [\overline{T}, \overline{Z}]$$
The individual-trajectory approach calculates $$N_k^{2}(t) = \frac{1}{N} \sum_{n=1}^{N} \mathcal{M}_k [T_p, Z_p]$$

In general, $$\mathcal{M}_k[\overline{T}, \overline{Z}] \neq \overline{\mathcal{M}_k[T_p, Z_p]}$$
These differences occur because microphysical processes depend nonlinearly on local temperature, vapor concentration, and particle abundance. 

## Example 1: Nucleation

Nucleation is particularly sensitive to temperature and supersaturation. 

For illustration, classical nucleation theory often involves a rate of the form $$J \prop exp(\frac{\Delta G^*}{k_BT})$$
where $\Delta G^*$ is the nucleation free-energy barrier. 

A relatively small differnece in local thermodyanmic conditions can therefore produce a large change in nucleation rate. 

Consider two parcels:
- Parcel A experiences rapid cooling and reaches conditions favorable for nucleation. 
- Parcel B remains warmer and experiences little nucleation. 

The average temperature may not represent either parcel's actual nucleation history. 

Consequently, applying a nucleation model to the mean temperature can suppress particle formation that occurs in the colder parcel. 

## Example 2: Coagualtion

The authors explicitly model coagulation using the following equation


$$
\frac{dN_k}{dt}
=
\frac{1}{2}
\sum_{j=1}^{k-1}
K_{k-j,j}N_{k-j}N_j
-
N_k\sum_{j=1}^{\infty}K_{k,j}N_j
$$


The collision terms depend on products of particle concentrations.  For example $$\overline{N_iN_j} = \overline{N_i}\overline{N_j} + Cov(N_i, N_j)$$
Thus, a model using mean particle concentrations does not generally reproduce the mean coagulation rate when particle concentrations fluctuate. 

This provides another reaso why averaging can change predicted aerosol evolution. 

## Broader scientific implication

This paper establishes that resolving the turbulent flow field is not sufficient if the thermodynamic histories are subsequently averaged before aerosol  microphysics is calculated. 

The sequence of operations matters because the microphysics is nonlinear and history dependent. 

There are two distinct levels of modeling fidelity
- Flow fidelity: How accurately are turbulent velocity, temperature, and dilution fluctuations represented ? 
- Microphysical fidelity: How accurately are those fluctuations propagated through nucleation, condensations, coagulation, and freezing. 


