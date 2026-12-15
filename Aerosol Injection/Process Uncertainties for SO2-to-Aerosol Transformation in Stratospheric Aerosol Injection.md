# Authors

Linz, Akherati, Ansell, Eastham, Gojla, Keutsch, Kuhn, MacMartin, Pierce, Ranjan

# Executive Summary

This paper investigates the physical and chemical processes governing the transformation of aircraft-injected sulfur dioxide into sulfate aerosols in the stratosphere, identifies uncertainties associated with individual processes, and quantifies how these uncertainties propagate into the resulting aerosol size distribution. 

The central argument is that existing global climate models do not adequately resolve the processes occurring between aircraft injection and the formation of radiatively effective aerosols. 

The principal contributions are:

- A systematic assessment of seven physical and chemical processes governing aerosol formation and evolution. 

- An investigation of aircraft wake physics under stratospheric flight conditions. 

- A new mathematical scaling for long-timescale stratospheric plume dilution. 

- Aerosol microphysical sensitivity simulations extending up to 10 days after injection. 

- Identification of critical knowledge gaps and experimental research requirements. 


One particularly important finding is that the magnitude of uncertainty in an individual process does not necessarily correspond to its influence on the final aerosol size distribution. Coagulation, despite being comparatively well understood, can influence particle size more significantly than nucleation, for which the uncertainty spans several order of magnitude. 

# Background and research motivation

## Limitations of volcanic analogs

Volcanic eruptions provide observational evidence for cooling potential of stratospheric sulfate aerosols. For example, the 1991 Mount Pinatubo eruption:
- Injected approximately 15-20 Mt of $SO_2$ into the stratosphere. 
- Produced approximately 0.3-0.5$^o$ C  of surface cooling in the following year. 
- Demonstrated that sulfate aerosols can persist in the stratosphere for a year or longer. 

However, the authors claim that volcanic eruptions are imperfect analogs for aircraft-based SAI. 

- Initial spatial distribution -> (Volcanic injection) Large volcanic plume -> (Aircraft injection) Narrow aircraft wake

- Release characteristics -> (Volcanic injection) Large episodic release -> (Aircraft injection) distributed release

- Initial mixing -> (Volcanic injection) Eruption-driven dynamics -> (Aircraft injection) Aircraft-induced turbulence and vortices

- Subsequent dilution -> (Volcanic injection) Large-scale atmospheric dispersion -> (Aircraft injection) Small-scale mixing, shear and filamentation.

- Microphysical environment -> (Volcanic injection) Volcanic plume conditions -> (Aircraft injection) Aircraft plume conditions


Consequently, reproducing volcanic aerosol observations does not necessarily establish that a climate model can accurately predict aerosol formation from aircraft-injected $SO_2$. 


# Limitations of global climate models

Typical global model resolutions in the stratosphere are approximately:

- Horizontal -> Spatial resolution: 100 km
- Vertical -> Spatial resolution: 1km

Aircraft emissions are effectively diluted instantaneously throughout a computational grid cell. 

This approximation neglects the elevated local concentrations, aircraft wake dynamics, gradual dilution and nonlinear microphysical interactions that occur at subgrid scales. 

The resulting uncertainties affect predictions of aerosol size distribution, radiative efficiency, atmospheric residence time and the amount of sulfur required to achieve a specified cooling target. 

# Physical and chemical processes governing aerosol formation

The authors identify seven interconnected processes, illustrated schematically in the paper:

1. Step 1: Aircraft released SO$_2$
2. Step 2: Aircraft wake mixing: Turbulence, vortex entrainment and descent
3. Step 3: Atmospheric dispersion: Wind shear, diffusion and filamentation
4. Step 4: Chemical oxidation: SO$_2$ $\rightarrow$ $H_2{SO_4}$ vapor
5. Step 5: Condensation: Growth of existing particles
6. Step 6: Nucleation: Formation of new particles
7. Step 7: Coagulation: Particles collisions and merging
8.  Step 8: Evolving aerosol size distribution
9. Step 9: Sunlight scattering: Radiative effects and cooling efficiency

Note: The processes overlap temporally and interact through nonlinear feedback mechanisms rather that occurring strictly sequentially. 

## Mixing in the aircraft wake

The aircraft wake establishes the initial conditions for subsequent atmospheric dispersion and aerosol microphysics. 

Unlike the troposphere, the stratosphere is strongly stratified and generally exhibits limited background three-dimensional turbulence. Consequently, aircraft generated turbulence is particularly important during the initial stages of plume evolution. 

The dominant mechanisms include:

- Turbulent mixing in the immediate aircraft wake
- Entrainment of emitted material into trailing vortices
- Vortex roll-up, descent and instability
- Vortex dissipation and buoyancy-driven redistribution. 
- Transition from aircraft-induced turbulence to background atmospheric turbulence. 

The study showed that aircraft mass increases the required lift and generally strengthens the trailing vortex system. Changes in the spanwise lift distribution can also alter the topology of the wake. 

The most important outputs of wake modeling for atmospheric microphysics are the initial plume dimensions, concentration distribution and spatial homogeneity after vortex dissipation. 

### Larger-scale dispersion and plume dilution

Following the dissipation of aircraft-induced turbulence, plume evolution is governed primarily by background stratospheric dynamics. 

The principal mechanisms are vertical wind shear, vertical diffusion, horizontal dispersion, intermittent three-dimensional turbulence and filamentation. 

Strong atmospheric stratification suppresses vertical motion, producing elongated and vertically thin structures. Vertical wind shear stretches these structures, changing the surface area available for diffusive mixing. 

### New analytical formulation

One of the original theoretical contributions of the paper is a long-timescale dilution model. The plume dilution is defined as $$D(t) = \frac{V(t)}{V_0} = \frac{C_0}{C(t)}$$

where $V_0$ is the initial plume volume. $V(t)$ is the effective plume volume. $C_0$ is the initial tracer concentration, $C(t)$ is the time-dependent tracer concentration, $S$ is the vertical wind shear, $K_z$ is the vertical turbulent diffusivity and $L_x$ is the initial plume dimension parallel to the shear. 

The derived concentration evolution is $$C(t) = C_0 exp(\frac{-4S \sqrt{K_z}}{3L_x} t^{3/2})$$
The corresponding dilution is $$D(t)  = exp\big( \frac{4S \sqrt{K_z}}{3L_x} t^{3/2} \big)$$
This establishes an exponential dependence on $t^{3/2}$, with dilution coefficient scaling as $$k \propto \frac{S \sqrt{K_z}}{L_x}$$
### Physical significance

The formulation demonstrates that dilution depends not only on atmospheric turbulence but also on the initial plume geometry. This establishes an important connection between aircraft-scale wake physics and subsequent atmospheric-scale dispersion. 

For the earlier stages of plume evolution, the authors adopt the empirical dilution scaling from Schumann et a. (1998): $$ D(t) \propto t^{0.8}$$.

The authors acknowledge that extending this empirical relationship to long wake ages is questionable and that improved coupling with wake-resolving simulations is necessary. 

*Research gap: Long-timescale dilution is potentially the largest unresolved physical uncertainty. Existing observations do not sufficiently characterize intermittent turbulence, plume filamentation and the evolution of concentrated aircraft plumes over several days.*

### Oxidation of SO$_2$ into $H_2SO_4$

Sulfur dioxide must undergo gas-phase oxidation before it can form sulfate aerosols. The dominant oxidation pathway involves the hydroxyl radical (OH). 

The leading-oder dependence of $SO_2$ consumption is $$ \frac{SO_2}{dt} = -k_{OX} [OH][SO_2]$$
Although the fundamental reaction kinetics are comparatively well established, OH availability within a concentrated plume remains uncertain. 

The oxidation rate is influenced by OH depletion, entrainment of background air, photochemical regeneration of OH and reaction involving $HO_2$. 

An important characteristic is the diurnal variation of OH. Sulfuric acid production is predominantly active during daylight, introducing periodic behavior into aerosol formation and growth. 

*Research gap: The chemistry of highly concentrated $SO_2$ plume is less well characterized thatn background stratospheric chemistry. Uncertainty in plume dilution therefore propogates directly into uncertainty in oxidation.*

## Condensation onto existing particles

Sulfuric acid vapor can condense onto existing aerosol particles rather than forming new particles. The condensation rate can be represented schematically as $$\frac{d m_p}{dt} = 4 \pi r_p D_v \beta (C_v - C_{eq})$$, where $r_p$ is the particle radius, $D_v$ is the vapor diffusivity, $\beta$ is the transition-regime correction and $C_v - C_{eq}$ is the vapor concentration driving force. 

Condensation increases particle mass and diameter without directly increasing particle number. 

Its importance depends on the available aerosol surface area, sulfuric acid concentration, particle size distribution and accommodation coefficient. 

A critical interaction exists between condensation and nucleation: condensation removes sulfuric acid vapor that would otherwise be available for forming new particles. 

## Nucleation (new particle formation)

Nucleation is the formation of new aerosol particles through molecular clustering, principally involving sulfuric acid and water.  Two mechanisms are considered:

- Neutral nucleation: Formation of stable molecular clusters without electrical charge
- Ion-induced nucleation: Formation of clusters stabilized by atmospheric ions.

The nucleation rate can be expressed generally as $$ J = f([H_2SO_4], T, RH, n_{ion})$$
Nucleation is particularly uncertain because of limited experimental measurements under the cold, dry conditions characteristic of the stratosphere. 

However, the resulting aerosol population does not respond proportionally to changes in nucleation rates. 

Higher nucleation rates consume more sulfuric acid, produce more particles competing for available vapor and increase opportunities for coagulation. These feedbacks buffer the effects of nucleation uncertainty. 

## Coagulation

Coagulation occurs when aerosol particles collide and combine into larger particles. 

For an idealized monodisperse population, the number concentration evolves according to $$\frac{dN}{dt} = - \frac{1}{2} KN^2$$
where $K$ is the coagulation kernel. 

The corresponding solution is $$N(t) = \frac{N_0}{1 + \frac{1}{2}KN_0t}$$
For a polydisperse population, the evolution is described y the Smoluchowski coagulation equation, which accounts for collisions between different particle sizes. 

Coagulation decreases total particle number, increases characteristic particle size and approximately conserves total aerosol mass in the absence of other processes. 

its distinguishing feature is that it continues even when sulfuric acid production, nucleation and condensation have largely ceased. Consequently, small uncertainties in coagulation can accumulate over extended periods. 

## Radiative effects

The effectiveness of sulfate aerosols depends on their ability to scatter incoming shortwave radiation relative to their mass.

For a spherical particle, the scattering cross section is $$\sigma_{sca} = \pi r_p^2 Q_{sca}$$ where $Q_{sca}$ is the scattering efficiency. The mass-specific scattering coefficient is $$\frac{\sigma_{sca}}{m_p}. = \frac{2 Q_{sca}}{4 \rho_p r_p}$$

Particle size therefore governs both optical efficiency and atmospheric residence time. 

Very small particles scatter sunlight inefficiently, while excessively large particles exhibit reduced mass-specific scattering efficiency and generally faster gravitational settling. 

The aerosol effective radius is a useful metric for characterizing the size distribution: $$r_{eff} = \frac{\int_0^{\infty}r^3n(r) dr}{\int_{0}^{\infty} r^2 n(r) dr}$$

The underlying optimal physics is comparatively well understood. The dominant uncertainty originates from predicting the aerosol population to which the optical calculations are applied. 

## Aerosol microphysics modeling framework

The authors use TOMAS-JAX, a python/JAX implementation of the TwO-Moment Aerosol Sectional model originally developed by Adams and Seinfield 2002. 

The implementation is a Lagrangian single-box model representing an expanding aircraft plume, coupled with gas-phase atmospheric chemistry. 

The model entrains background atmospheric constituents as the plume expands according to a prescribed dilution history. 

The model architecture is as follows:

- Aerosol representation -> Sectional size distribution
- Number of size bins -> 80
- Dry particle diameter range -> 1.7nm - 17.5 $\mu$m
- Tracked aerosol quantities -> Particle number and sulfate mass
- Gas-phase chemistry -> 36 species stratospheric mechanism
- Nucleation -> Dunne at al 2016
- Condensation -> Fuchs-Sutugin transition-regime mass transfer
- Coagulation -> Brownian kernel with Fuchs correction
- Water uptake -> $H_2SO_4$-$H_2O$ equilibrium
- Chemistry integration -> Implicit stiff ODE solver
- Chemistry-microphysics coupling -> Operating splitting
- Coupling interval -> 600s
- Simulation duration -> Up to 10 days

For a generic chemical species, the governing concentration equation can be represented as $$ \frac{d C_i}{dt} = P_i - L_i + \frac{1}{V} \frac{dV}{dt} (C_{i,bg} - C_i)$$

where $P_i$ ad $L_i$ represent chemical production and loss, respectively. 

This formulation captures the competition between chemistry and dilution. 

In the paper, the reference simulation represents summertime injection into the present-day subtropical stratosphere. The conditions are documented in Table 2 on page 26. 

The model accounts for interaction between gas-phase chemistry and the evolving aerosol surface area, composition and size distribution. However, it does not spatially resolve concentration gradients within the plume. 

### Sensitivity analysis and principal results

The sensitivity analysis investigates how uncertainties in atmospheric conditions, dilution, chemistry and aerosol microphysics effect the resulting particle size distribution. 


###  Influence of background atmospheric conditions

Three background atmospheric scenarios are investigated:

- High-latitude injection at 15 km with background aerosol as relatively young stratospheric air
- Subtropical injection at 20 km with background aerosol as aged stratospheric air
- Existing SAI deployment at 20 km with background aerosol as elevated sulfate aerosol burden

The third scenario represents a stratosphere subjected to substantial prior SAI, corresponding to approximately 1.5$^oC$ of cooling.  The existing aerosol population strongly influences the competition between nucleation and condensation. 

In a relatively clean stratosphere, limited background aerosol surface area allows sulfuric acid vapor to accumulate, supporting new particle formation. 

In a stratosphere with an elevated aerosol burden, existing particles provide a substantial condensation sink, suppressing new particle formation. 

Fig. 13 demonstrates that nucleation remains active after 10 days in the clean-background simulation but has effectively ceased in the existing-SAI scenario. 

*Implication: SAI exhibits an intrinsic diminishing return. Increasing the background sulfate burden changes the microphysical response to additional $SO_2$, potentially reducing the cooling efficiency per unit injected mass. Existing climate models capture this general behavior, but may not adequately represent its magnitude.*

### Influence of plume dilution

Five dilution scenarios are considered, representing different vertical diffusivities, initila plume geometries and intermittent turbulence. 

One of the most scientifically significant comparisons is between continous dilution and intermittent turbulent mixing. 

Although the two scenarios produce equivalent total dilution after seven days, they generate substantially different aerosol size distributions. 

The intermittent turbulence simulation produces a pronounced particle-size peak around 150 nm by day seven, which continue to evolve through day ten. No equivalent dominant peak develops in the continuous simulation. 

This establishes that aerosol evolution is path dependent: $$D_1(t_f) = D_2(t_f) \ne n_1(r,t_f) = n_2(r, t_f)$$
The final aerosol distribution depends on the complete dilution history rather than simply the total amount of dilution. 

*Implication: Constant effective diffusivity may be insufficient for representing plume-scale aerosol evolution. Stocastic representations of intermittent turbulence could be necessary.*

### Influence of the diurnal cycle

The authors compare simulation using interactive atmospheric chemistry against simulations with a constant OH concentration. 

Interactive chemistry captures daytime sulfuric acid production and nighttime OH depletion. 

At day ten, the interactive chemistry simulation exhibits more particles around 100 nm and a more distinct nucleation-related peak. 

However, the distributions become increasingly similar over time, suggesting that the influence of the diurnal cycle may diminish over longer timescales. 

An unresolved questions is whether intermittent turbulence occurring at different times of day count substantially alter this conclusion. 


## Sensitivities to condensation, nucleation and coagulation

### Condensation

Reducing the condensation accommodation coefficient from 1 to 0.5 produces relatively small changes in the aerosol size distribution. 

Reduced condensation increases the available sulfuric acid vapor concentration, partially compensating for the lower condensation efficiency. it also supports slightly higher nucleation rates. 

*Conclusion: Condensation uncertainty has a relatively small influence within the investigated parameter range*


### Nucleation

Nucleation rates are varied between 0.01 and 100 times the baseline values, spanning four orders of magnitude.  

Despite this enormous uncertainty range, the resulting differences are considerably smaller:

- Less than an order of magnitude difference in particle abundance at individual sizes. 
- Approximately a factor-of-two difference at radiatively relevant sizes. 
- Approximately a factor-of-two difference in total particle number and surface area after ten days. 

This demonstrates strong buffering through competition for sulfuric acid and coagulation of newly formed particles. 


### Coagulation

Coagulation rates are varied between 0.5 and 2 times the baseline value. 

Despite the comparatively narrow uncertainty range, coagulation produces the largest changes among the investigated microphysical parameters. 

The principal reason is that coagulation operates continuously, including during nighttimes and after sulfuric acid production has ceased. 

Fig. 18 on page 34 demonstrates the progressive divergence of the particle size distributions under different coagulation rates. 

*Central finding: A factor-of-four uncertainty in coagulation produces comparable or greater changes in aerosol size distribution than a factor of 10,000 uncertainty in nucleation.*

## Overall assessment of process uncertainties

The following points synthesize the authors assessment of the seven processes. The uncertainty and importance classifications are quantitative rather that statistically derived rankings:

	Process.   Current understanding.       Influence on aerosol prediction

- Aircraft wake mixing -> Limited -> High
- Larger-scale dispersion -> Limited -> Very high
- $SO_2$ oxidation -> Relatively good -> High through coupling with dilution
- Condensation -> Relatively good -> Low sensitivity within tested range
- Nucleation -> Highly uncertain -> Significant but strongly buffered. 
- Coagulation -> Relatively good -> Very high, particularly over long timescales
- Radiative scattering -> Well established -> Primarily dependent on predicted particle sizes

The distinction between process uncertainty and system sensitivity is fundamental to the paper. 

For an aerosol property $Q$ dependent on uncertain model parameters $\theta_{i}$, this distinction can be expressed conceptually as: $$\Delta Q_i \approx \frac{\partial Q}{\partial \theta_i} \Delta \theta_i $$
A s with small parameter uncertainty can still dominate output uncertainty if the system is sufficiently sensitive to that parameter. 

Moreover, the interactions between processes mean that independent sensitivity studies cannot necessarily characterize the complete uncertainty of the coupled system. 

# Limitations of the present study

The paper acknowledges several important limitations:

- Limited temporal extent: Simulations extend to a maximum of ten days, whereas aerosol residence times and climate-relevant processes operate over months to years. The cumulative importance of coagulation cannot therefore be fully quantified. 

- Single-plume representation: The analysis does not resolve interactions between multiple aircraft plumes or their collective evolution under sustained SAI development. 

- Spatially homogeneous microphysics: The single-box model cannot explicitly resolve concentration gradients, localized nucleation or heterogeneous mixing within the plume. 

- Prescribed dilution: Atmospheric dispersion is imposed through analytical and empirical relationships rather than fully coupled with the chemistry and microphysics.

- Simplified long-timescale dispersion: The proposed analytical dilution formulation relies on idealized plume geometry and assumptions regarding shear and diffusion. 

- Incomplete characterization of coupled uncertainties: Most sensitivity studies vary individual parameters. Simultaneous variations and correlations between uncertain processes remain insufficiently explored. 

- Limited observational validation: Representative measurements of aircraft-generated $SO_2$ plumes in the stratosphere are not currently sufficient to establish the accuracy of the integrated modeling framework. 


- Consequently, the results should be interpreted as a process-level sensitivity assessment rather than a quantitative prediction of deployment-scale SAI efficiency. 


# Conclusions

The paper establishes that predicting sulfate aerosol formation following aircraft-based $SO_2$ injection requires a multiscale, multi-physics treatment spanning aircraft aerodynamics, atmospheric dispersion, photochemistry and aerosol microphysics. 

Its most important conclusions are:

- Volcanic eruptions are insufficient analogs for the small-scale processes governing aircraft-injected $SO_2$ transformation. 

- Aircraft wake mixing establishes critical initial conditions for subsequent plume dispersion and chemical evolution.

- Long-timescale dilution is potentially the largest unresolved physical uncertainty, and its temporal history influences aerosol formation. 

- Nucleation uncertainty is strongly buffered by competing microphysical processes. 

- Coagulation has a disproportionately large influence because its effects accumulate continuously. 

- The background aerosol population governs the microphysical response to additional sulfur injection, contributing to diminishing SAI efficiency. 

- Existing climate models omit important subgrid-scale processes, introducing uncertainties into deployment-scale predictions. 

- Integrated experimental validation is needed to establish confidence in the coupled process models. 


# Aircraft wake and [[TOMAS JAX]]

The paper connects aircraft wake physics and TOMAS-JAX primarily through plume dilution and the temporal evolution of plume volume. 

However, there is an important distinction: the paper establishes a physical connection between the two modeling frameworks, but it does not directly couple the aircraft CFD simulations with TOMAS-JAX. Instead, TOMAS-JAX uses a prescribed, time-dependent plume expansion model. 

The overall modeling framework is described as follows:

- Step 1: Aircraft wake physics: Wake vortices, downwash, turbulent mixing and air entrainment. Lasts from seconds to minutes. 

- Step 2: Initial plume characteristics: $V_0$, $C_{SO_2}$, $L_x$, $L_z$. There are the plume volume, concentration and dimensions. 

- Step 3: Atmospheric dispersion: Takes into account atmospheric shear, diffusion and background air entrainment: $$D(t) = \frac{V(t)}{V_0}$$. Lasts from minutes to days. 

- Step 4: TOMAS-JAX computes $SO_2$ oxidation, nucleation, condensation and coagulation. 

- Step 5: Aerosol size distribution and evolution

## What does aircraft wake modeling provide ? 

The aircraft wake investigation in Appendix A is intended to establish the initial conditions for subsequent atmospheric dispersion and aerosol evolution. 

The quantities of interest are:

- Initial plume volume: Determines the initial $SO_2$ concentration. 
- Plume cross-sectional area: Governs bulk dilution
- Vertical plume extent: Influence subsequent dispersion under atmospheric shear
- Horizontal plume extent: Influences the rate of relative plume expansion
- Spatial concentration distribution: Determines local chemical and microphysical reaction rates
- Air entrainment rate: Governs dilution and replenishment of atmospheric species

The authors recognize that these quantities depend on aircraft configuration, loading, wake vortex dynamics and injection strategy. 

For a prescribed injected $SO_2$ mass, the initial mean mass concentration can be expressed as $$C_{SO_2,0} = \frac{M_{SO_2}}{V_0}$$. Consequently, different aircraft wake characteristics can produce different initial concentrations even when the injected mass remains unchanged. 

## How is plume dilution actually modeled in the paper ?

The authors divide plume dilution into to temporal regimes:

### Aircraft induced dilution

For the first $10^4$ seconds (approximately 2.78 hours), the authors adopt the empirical dilution relationship from [[Dilution of Aircraft Exhaust Plumes at Cruise altitudes]] by Schumann et al. 1998: $$D(t) = max(1, t^{0.8})$$
where time is expressed numerically in seconds. This is particularly important because the initial dilution history is taken from an empirical relationship, rather than from the aircraft wake simulations presented in the paper. 

### Atmospheric shear and turbulent diffusion

For longer timescales, section 2.2 in the paper derives a new analytical formulation for plume dilution: $$ D(t) = exp( \frac{4S \sqrt{K_z}}{3 L_x} t^{3/2})$$
where:
- $S$ is the vertical wind shear magnitude
- $K_z$ is the vertical turbulent diffusivity
- $L_x$ is the initial horizontal plume dimension along the direction of shear
- $t$ is the plume age for this analytical formulation.

The authors approximate the plume as a rectangular prism whose width and depth are governed by aircraft wake mixing and whose length is governed by the aircraft velocity and injection duration. 

The combined dilution model used in TOMAS-JAX is therefore: $$
D(t)=
\begin{cases}
\max(1,t^{0.8}), & t\leq 10^4 \\[6pt]
1585\exp\left[k(t-10^4)^{3/2}\right], & t>10^4
\end{cases}
$$
where $k$ represents the combined influence of atmospheric shear, diffusivity and plume geometry.  Details for the plume dilution model are found in [[Linnz dilution model]]


The dilution history constitutes the principal input connecting dispersion physics to TOMAS-JAX. 

### What exactly is passed to TOMAS-JAX ? 

TOMAS-JAX is implemented as a Lagrangian single-box model with an expanding volume. 

The baseline configuration in table 2 uses the following inputs:

- Injected $SO_2$ mass: 1,000 kg
- Initial plume width: 10 m
- Initial plume depth: 10 m
- Initial plume length: 15 km
- Initial plume volume: $1.5 \times 10^6$ $m^3$
- Initial $SO_2$ concentration: $6.27 \times 10^{15}$ molecules/$cm^3$
- Injection altitude: 20 km
- Temperature: 210 K
- Pressure: 55 hPa
- Aerosol size bins: 80
- Chemistry-microphysics coupling interval: 600s

The plume volume subsequently evolves according to $$V(t) = V_0 D(t)$$
The expanding box entrains background stratospheric air, including oxidants, gases and pre-existing aerosols. 

An equivalent mathematical representation of this entrainment, for an arbitrary species $i$, is $$ \frac{d C_i}{dt} = R_i + \frac{1}{V} \frac{dV}{dt} (C_{i,{bg}}- C_i)$$
where $R_i$ represents chemical and microphysical production and loss. This equation illustrates the physical coupling; it is not reproduced verbatim from the paper.

Notice that the relevant coupling parameter is not simply the plume volume but also its relative expansion rate: $$ \lambda_{dill}(t) = \frac{1}{V} \frac{dV}{dt}  = \frac{d ln D}{dt}$$.

## How does aircraft wake dilution affect microphysics ?

The connection is through the concentration-dependent nature of chemical and microphysical processes. 

- $SO_2$ oxidation: Plume dilution replenishes $OH$ through background air-entrainment while reducing $SO_2$ concentration. 
- Nucleation: Plume dilution alters $H_2SO_4$ vapor concentration and supersaturation. 
- Condensation: Alters vapor availability and introduces pre-existing background aerosols.
- Coagulation: Reduces particle number concentration and therefore collision frequency
- Aerosol growth: Alters the competition between new particles and new particle formation and growth of existing particles. 

For example, the $SO_2$ oxidation rate depends on both $SO_2$ and $OH$ concentrations: $$R_{OX} \propto [SO_2][OH]$$. Similarly, the coagulation rate between the two particle population scales as $$R_{coag,ij} \propto \beta_{ij} N_i N_j$$
Both processes are therefore sensitive to the dilution history. 

## Does the dilution history actually matter ? 

The authors compare two scenarios:

- Continuous atmospheric dilution.
- Intermittent dilution with a strong turbulent burst.

Both scenarios achieve the same cumulative dilution after seven day. 

Nevertheless, they produce significantly different aerosol size distributions. The turbulent-burst case develops a pronounced peak at approximately 150 nm diameter, which remains dominant at day 10. 

The aerosol size distribution is path dependent. Knowing only the final plume volume or dilution ratio is insufficient to predict aerosol evolution. 

This is one of the strongest arguments in the paper for improving the fidelity of plume dispersion modeling. 

# What is missing in the paper ?

- CFD derived plume dilution supplied to TOMAS-JAX
- CFD-derived initial plume dimensions supplied to TOMAS-JAX
- Spatially resolved aerosol microphysics within the wake
- Integrated CFD-dispersion-microphyscs validation

