
The model employed for this study is a parcel model of jet plume aerosol microphysics developed back in the 1990s, with microphysics algorithms and nucleation thermodynamics that have been subsequently improved. 

The key improvements include explicit treatment of the evaporation of neutral and charged clusters, new algorithms to consider ion-dipole interactions that are important for both stability of charged clusters and growth enhancement, development of quasi-unary nucleation scheme for $H_2SO_4-H_2O$ binary nucleation, and extensive usage of thermodynamic data from laboratory measurements and quantum chemistry calculations to constrain the composition and stability of prenucleation clusters. 

All of there are important for resolving explicitly the dynamic evolution of clusters/particles under extreme conditions such as $H_2SO_4$ SAI in stratospheric plumes, as demonstrated in this study. 

The kinetic model explicitly solves the complex interactions among ions, neutral and charged clusters of various sizes, vapor modelcules, and pre-existing particles. It was originally developed to overcome several limitations of the classical nucleation model in applications to aircraft wakes. 

First, the steady-state Boltzman cluster distribution assumption implied in the classical nucleation model is nly approximately valid in rapidly changing aircraft exhaust plumes, where cluster formation and concentrations are limited by kinetics 15,20. 

Second, the bulk capillarity assumption is not strictly valid ina. rapidly cooling aircraft plume where the $H_2SO_4$ super-saturations are so high that critical nucleation embroys consist of only a few modelcules. 

Third, the classical nucleation model does not take into account the scavenging of prenucleation clusters by large concentrations of soot particles in the fresh aircraft exhaust. 

Finally, the classical nucleation model does not have the capability of treating the evolution of chemiions and their influences on cluster formation and particle growth. 

The kinetic nucleation model developed by Yu and Turco not only addresses these liitations but also neables continous improvmeent of the model by incorporating into it molecular bonding and clustering thermodynamic data derived from experimental measurements and quantum chemistry calculations, which significantly reduces the uncertianty in the prediced particle formation rates and improves agreements with measurements. 

it should be noted that the improvement and application of the kinetic nucleation model in the last two decades are mostly for the conditions in the background ambient atmosphere, as opposed to those in the rapidly evolving aircraft exhaust plumes. 

In the present work, the improved kinetic nucleation model is adapted and implemented back to the original jet plume parcel model for simulating particle formation in the aircraft plume. 

The kinetic nucleation and aerosol microphysics model uses a discrete-sectional bin structure to repreent the sizes of clusters/particles, starting from a single unhydrated $H_2SO_4$ modelcule (effective dry diamter 0.54 nm) to particles of tens of micrometers. In this work, we use 112 bins to conver the particle size (diameter) range of 0.54 nm-41.6 $\mu m$, with the first 20 bins as discrete bins. 

Three types of aerosols are treated in the model: nucleated sulfuric acid particles, soot/impurity particles, and background aerosols. In the presence of chemiions, sulfuric acid particles are further separated into neutral, positively charged, and negatively charged clusters/particles. 

The amount of injected sulfuric acid scavenged by soot/impurity particles and background particles through $H_2SO_4$ direct condensation and coagulation of formed sulfuric acid particles by these particles is tracked separately. 

[[Injection altitude, ambient conditions, aircraft information and plume dilution]]

[[Results]]

