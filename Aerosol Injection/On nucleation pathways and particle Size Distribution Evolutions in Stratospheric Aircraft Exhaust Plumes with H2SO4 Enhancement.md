# Authors
Yu et al. 2024

# Central message

The authors investigate the formation and evolution of sulfuric acid aerosols following direct injection of $H_2SO_4$ vapor into aircraft exhaust plumes at stratospheric altitudes. They employ a kinetic nucleation and aerosol microphysics model coupled with an empirical plume dilution model. 

# Key findings

The principal finding is that plume dilution and particle self-coagulation largely govern the final particle size distribution, rather than the initial nucleation mechanism. 

The key findings are:

- Particle nucleation occurs within approximately 6-20 milliseconds of emission. 
- Nucleation occurs while the exhaust plume is still hot and extremely dry. 
- Ion-mediated nucleation occurs first, but neutral homogeneous nucleation converts most of the injected sulfuric acid vapor into particles. 


- At higher sulfur injection rates, nucleation is predominantly unary (pure $H_2SO_4$), rather than binary $H_2SO_4-H_2O$. 

- Subsequent particle growth is dominated by self coagulation. 

- Different plume dilution rates produce mean particle diameters ranging from 130 to 487 nm, despite identical sulfur injection rates. 

- The authors explicitly recommend CFD-based plume dispersion studies to address the limitations of their emperical dilution model. 

The paper considers direct $H_2SO_4$ injection rather than $SO_2$ injection. 

# Numerical methods

The framework consists of two principal components:

- Plume dilution model: Governs plume expansion, temperature evolution, relative humidity and mixing with ambient air. 

- Kinetic aerosol microphysics model: Governs nucleation, condensation, evaporation, coagulation, ion interactions and scavenging by pre-existing particles. 

The aerosol microphysics model employs 112 discrete-sectional size bins, covering particle diameters from 0.54 nm ( a single unhydrated $H_2SO_4$ molecule) to 41.6 $\mu$m. 

Three populations of aerosols are considered: newly nucleated sulfuric acid particles, soot and impurity particles, and background atmospheric aerosols. 


# Aircraft and atmospheric conditions

The authors adopt the characteristics of the DLR ATLAS research aircraft:

- Flight altitude: 20 km
- Ambient temp: 217 k
- Ambient pressure: 55 hPa
- Ambient relative humidity: 0.6%
- Background aerosol median diameter: 500 nm
- Exhaust temperature: 624 K
- Fuel flow rate: 0.164 kg/s
- Background aerosol surface area: 10 $\mu$$m^2$/$cm^3$
- Baseline impuriuty fraction: 0.1%
- Simulation duration: 5 days


Two primary sulfur injection rates (SIR) are investigated 0.1 and 3 kg S/km. A broader sensitivity analysis covers 0.001-10 kg S/km

# Plume dilution method

The authors adopt the empirical bulk dilution relationship developed by Schumann et al. 1998: $$ DR(t) = 7000 \bigg(\frac{t}{t_0} \bigg)^{0.8}$$
where $t_0 = 1 s$, and the original relationship is valid over $$ 0.006 < t < 10^4 s$$
The dilution ratio is defined as the ratio of plume gas mass to the mass of fuel burned. 

The plume cross-sectional area is subsequently calculated as $$ A(t) = \frac{DR(t) m_{fuel}}{\rho(t)}$$
where:

- $A$ is the plume cross-sectional area. 
- $m_{fuel}$ is the fuel mass burned per unit flight distance. 
- $\rho$ is the density of the exhaust plume
- $DR$ is the bulk dilution ratio. 

For dimensional consistency, the fuel mass per unit distance must be expressed in $kg/m$ when calculating area in $m^2$. 

For plume ages beyond $10^4$ seconds, the authors adopt a different power-law relationship: $$DR(t) = DR_1 \bigg(\frac{t}{t_1} \bigg)^\gamma $$

where $t_1 = 10^4 seconds$ and $\gamma = 1.5$ seconds. 

The fundamental assumption is that the plume is uniformly mixed across its entire cross-section. 

Consequently, the model predicts cross-sectionally averaged concentrations rather than spatially resolved concentration distributions. 

# Sensitivity to plume dilution

The authors recognize that the Schumann dilution relationship represents an average of numerous aircraft plume measurements and that the considerable variability exists in the underlying experimental data. 

They therefore introduce three dilution scenarios:

- Slow dilution (SD): DR = $2650t^{0.63}$
- Average dilution (AD): DR = $7000t^{0.80}$
- Fast dilution (FD): $DR = $21288t^{0.99}$

Here, time is expressed numerically in seconds. 

### Effect on final particle size

For an identical sulfur injection rate of 3 kg S/km, the authors obtain substantially different particle diameters after five days:

- Slow: 487 nm
- Average: 257 nm
- Fast: 130 nm

The physical explaination is straightforward.

-  Slower dilution maintains higher particle concentrations for longer periods, promoting coagulation and the formation of larger particles. 

- Faster dilution reduces particle collision rates, resulting in smaller particles. 

# Limitations of the study

The authors explicitly acknowledge several limitations that are particularly important from an aircraft wake modeling perspective

- Uniform plume mixing: The model cannot resolve spatial variations in sulfuric acid concentrations, temperature, dilution or particle size across the plume. 

- Aircraft-specific dilution characteristics:  The Schumann relationship is based on measurements from existing aircraft. its applicability to specialized high-altitude aircraft, different engine architectures and different injection locations remains uncertain. 

- Absence of resolved wake physics: The framework does not explicitly resolve jet-vortex interactions, wingtip vortex roll-up, wake descent or individual engine plume merging. 

- Extrapolation of nucleation thermodynamics: The predicted nucleation temperature exceed the validity ranges of several thermodynamic parameterizations used in the model. 

- Limited experimental validation: Laboratory and field measurements at the predicted high sulfuric acid concentrations and temperatures are needed. 


- Limited simulation duration: The simulations extend to five days and do not capture the longer-term global evolution of stratospheric aerosols. 

# Important research gap identified by the authors

on page 6942, the authors explicitly recommend future investigations using:

- CFD to characterize aircraft-specific dilution. 
- Multilayered plume models to capture cross-sectional inhomogeneity. 
- Full coupled LES-microphysics simulations. 
- Investigation of injection location effects on plume dilution and particle formation. 

**The authors acknowledge that spatially nonuniform dilution across the plume cross-section may produce different nucleation rates, particle growth rates and particle distributions. 


# Relevance of plume cross sectional area

The authors discuss the plume cross-section in three contexts: 

- Cross-sectional area estimation
- Uniform mixing assumption
- Spatial inhomogeneity in dilution

## Uniform mixing assumption

On page 6937, the authors explicitly state:

** it should be noted that our simplified dilution parameterization assumes uniform mixing across the plume cross-section, representing average conditions within the exhaust plume**

This is an important modeling assumption. At any given plume age, the model treats the entire cross-section as having spatially uniform thermodynamic conditions and species concentrations.

![[Pasted image 20261124122816.png]]

Their model does not distinguish between high-concentration regions within the vortex cores and low concentration regions elsewhere in the wake. 

## Evolution of the plume cross-sectional area

Figures 1, 2 and 3 present the temporal evolution of the plume cross-sectional area. 

For the baseline aircraft configuration and dilution model, the authors report that the plume cross-sectional area reaches 37.3 km^2 after five days. 

They also demonstrate that slower dilution results in slower expansion of the plume cross-section and slower cooling of the exhaust. 

# Inhomogeneity across the plume cross-section

Perhaps, the most important statement for my research appears on page 6942, section 4:

** In addition, the likely inhomogeneity in dilution accross the plume cross-section my differentiate the nulceation and growth and hence particle size distributions, and studies using more accurate plume dispersion model alternatives such as the multilayered plume of a fully coupled LES-microphysics simulation should be carried out. 

The authors therefore explicitly recognize that a single bulk dilution ratio may be insufficient to characterize aerosol evolution. 

They also acknowledge that the injection location and engine architecture may influence the dilution characteristics and recommend using CFD to investigate these uncertainties. 


