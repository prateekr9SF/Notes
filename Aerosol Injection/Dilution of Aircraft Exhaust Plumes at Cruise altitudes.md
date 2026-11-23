
## Authors: 

Schumann et al. 


## Central finding

The authors establish an emperical relationship describing how aircraft exhaust plumes dilute with atmospheric air over time, using measurements from more than 70 plume encounters involving subsonic and supersonic aircraft. 


Their principal result is $$N(t) = 7000 \big( \frac{t}{1s}\big)^{0.8}$$
where $N$ is the bulk dilution ratio, defined as the mass of air in the plume per unit mass of fuel urned. 

This relationship approximately describes plume dilution from milliseconds to several hours, although individual measurements exhibit substantial scatter. 

This paper is primarly an experiemntal synthesis and empirical modleing study, rather than a new CFD or LES investigation. 


## How is plume dilution defined ? 

The authors define the dilution ratio as $$N = \frac{m_{plume}}{m_{fuel}}$$
where both masses are evaluated per unit aircraft flight distance. 

For a passive tracer $i$, the increase in its mass concentrations above ambient is $$\Delta c_i = \frac{EI_i}{N} $$

where $EI_i$ is the emission index in Kg of species per kg of fuel. 

This relationship means that, for a fixed emission index, the tracer concentration decreases inversely with dilution. 

For gaseous species, the excess volume mixing ratio becomes $$\Delta r_i = \frac{EI_i M_{air}}{M_iN}$$
where $M_i$ and $M_{air}$ are the molar masses of the species and air. 

## Temperature-based dilution

The authors also derive dilution from the excess temperature: $$\Delta T = \frac{Q_{eff}}{c_p N}$$
with $Q_{eff} = (1- \eta)Q$. Here, $Q$ is the specific combustion heat, $\eta$ is the overall propulsion efficiency, and $c_p$ is the specific heat capacity. Thus, measurements of temperature above ambient can independently constraint plume dilution. 

## Experimental method

The authors compile measurements of several exhaust tracers from different aircraft and flight campaigns. The dataset spans plume ages from approximately 0.006 seconds to 5700 seconds, with additional modeled estimates for the earlier stages of exhaust mixing. 

### Measurement techniques


| Observable | Measurement approach | Purpose |
|---|---|---|
| CO₂ | Infrared spectroscopy | Estimate dilution using a nearly conservative tracer |
| NOₓ | Chemiluminescence | Estimate dilution from nitrogen oxides |
| NOᵧ | Chemiluminescence with catalytic conversion | Estimate dilution using total reactive nitrogen |
| SO₂ | Ion-molecule reaction mass spectrometry | Estimate sulfur-containing exhaust dilution |
| H₂O | Lyman-alpha hygrometry | Estimate dilution using emitted water vapor |
| Temperature | Resistance thermometry and infrared spectroscopy | Estimate dilution from exhaust heat |
| Contrail diameter | Video observations | Infer plume cross-sectional area and dilution |


The measurements cover commercial aircraft, Concorde, and research aircraft includig the ER-2 and ATTAS. 

Notably, the ER-2 measurements were conducted at approimately 20 km altitude, while Concorde plume measurements were obtained aroud 16 km. THis extends the dataset into the lower stratosphere. 

## Main quantitative results: Dilution as a function of plume age

The emperical dilution law is $$ N(t) = 7000 \bigg( \frac{t}{t_0}\bigg)^{0.8}, t_0 =1s$$
The following values are calculated directly from Eq. 6:


| Plume age (s) | Predicted dilution ratio N |
|---:|---:|
| 0.01 | 176 |
| 0.1 | 1,109 |
| 1 | 7,000 |
| 10 | 44,167 |
| 100 | 278,679 |
| 1,000 | 1,758,321 |
| 10,000 | 11,094,253 |


Note: This is an interpolating relationship, not a universal physical law. The authors estimate that fir from scattered measurements rather than performing a formal statistical regression, and state that it is most representative of young plumes, approximately 1-50 seconds old. 


## Physical regimes governing aircraft plume dilution


| Regime | Characteristic timescale | Dominant physics |
|---|---|---|
| Jet regime | ~10 s | Turbulent mixing between exhaust jets and ambient air |
| Vortex regime | ~100 s | Wingtip vortex dynamics and exhaust entrainment |
| Vortex-breakup regime | ~3 min | Breakdown of coherent vortices and enhanced mixing |
| Atmospheric dispersion | ~3 h | Background turbulence, wind shear, and stratification |


These timescales are representative rather than strict boundaries. 

How does the mixing rate change ? 

The authors discuss a non-monotone evolution of the normalized mixing rate: $$\frac{1}{N} \frac{dN}{dt}$$

The qualitative behavior is:
- Jet regime: Rapid mixing due to strong exhaust turbulence
- Vortex regime: Mixing becomes relatively weak while coherent vortices remain stable
- Vortex breakup: Mixing increases as the vortex destabilize
- Atmospheric dispersion: Mixing is governed increasingly by ambient turbulence, shear, and atmospheric stability. 

Consequently, a single power law cannot capture all the detailed variations in instantaneous mixing rate. 

## Relationship between dilution and plume diameter

The authors relate plume dilution to the plume cross-sectional area using mass conversation: $$A = \frac{\pi D^2}{4} = \frac{\dot{m}_{fuel}N}{\rho U}$$

where $A$ is the plume cross-sectional area. $D$ is the equivalent plume diameter, $\dot{m}$ is the fuel mass flow rate, $\rho$ is the plume gas density and $U$ is the aircraft flight speed. 

For fixed fuel flow, density and flight speed, we have: $$D\prop \sqrt{N}$$ Combining this with the emperical dilution law gives the illustratiive scaling $$D \prop t^{0.4}$$


This derived scaling applies to the equivalent bulk plume diameter under the stated assumptions, not necessarily to the visible diameter of an evolving contrail. 

The authors use observed contrail diameters from the ATTAS aircraft to infer dilution at very young plume ages. 

It combines measurements form multiple aircraft and tracer species with modeled estimates of near-field jet mixing and wake-dispersion. 

The important observations are:

1) The dilution ratio increases by several orders of magnitude between milliseconds and hours. 
2) Different aircraft generally exhibit comparable fuel-normalized dilution behavior
3) The empirical $t^{0.8}$ law provides a useful approximate description despite substantial scatter. 
4) The modeled mixing behavior exhibits departures from the simple power law, particularly during wake-vortex evolution. 



## Model limitations

The authors identify several important limitations

- Measurement uncertainty: Sampling aircraft do not always pass through the plume centerline. Since concentration varies across the plume, an off-axis encounter may overestimate bulk dilution. 
- Atmospheric variability: Wind shear, stratification, and background turbulent affect plume dispersion. The empirical relationship does not explicitly include these variables. 
- Aircraft-specific effects: Engine configurations and wake dynamics influence near-field mixing, even though the observatons show braodly similar dilution magnitudes acros aircraft. 

- Lack of detailed spatial information: The dilution ratio represents a bulk property. it does not describe the full thtee-dimensional concentration distribution or the local thermodynamic histories of individual fluid parcels. 


## Main conclusions

1.  Aircraft exhaust dilution can be estimated using measured concentrations of gaseous tracers, temperature increases, and plume dimensions. 

2.  Measurement from more than 70 plume encounters support an approximate dilution relationship $N \prop t^{0.8}$.
3. Aircraft of different sizes and propulsion configurations exhibit broadly comparable fuel-normalized dilution behavior within the observed scatter. 
4. The mixing rate varies across the jet, vortex, vortex-breakup, and atmospheric dispersion regimes.
5. Atmospheric stratification and wind shear significantly affect dilution at longer plume ages. 

