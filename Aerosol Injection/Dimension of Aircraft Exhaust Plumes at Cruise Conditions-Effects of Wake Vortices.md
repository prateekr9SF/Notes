
## Authors:

Unterstrasser et al
## Objective

Investigate how aircraft wake vortices influence the transport, dilution, and spatial distribution of exhaust emissions during the first fix minutes after release at cruise altitude

## Numerical methodology

- LES: uses EULAG, with selected simulations independently reproduced using NTMIX
- Particle tracking: Approximately 75 million Lagrangian simulation particles represent passive exhaust tracers
- Aircraft: Boeing 747/ A340 class, with a 60 m wingspan
- Computational domain: 384 x 400 x 786 m, with 1 m transverse/vertical and 2 m longitudinal resolutions
- Wake initialization: Fully rolled up counter-rotating Lamb-Oseen vortices with initial circulation $\Gamma_0: 458 m^2/s$
- Atmospheric conditions: Stably stratified upper troposphere, with sensitivity studies covering atmospheric stability, turbulence intensity, wind shear, and vortex circulation
- Chemical reactions, aerosol coagulation, and particle microphysics are not modeled. 

-

## Key findings

### Wake vortices dominate initial exhaust dispersion

The descending counter-rotating vortex pair entrains exhaust and transports it several hundred meters below the original flight altitude. Secondary vortex structures subsequently detrain some exhaust, creating a plume extending back to the cruise altitude. 

### Atmospheric stratification strongly controls vertical plume transport

 Strong stratification accelerates vortex breakup and limits downward transport to approximately 400 m.
 
Weaker stratification allows vortices to descend nearly 500 m.

Stratification has a substantially greater influence on vertical plume structure than ambient turbulence intensity. 

### Wake-induced mixing produces substantial dilution


After six minutes, the simulations predict:

- Vertical plume extend is 400-550 m
- Plume cross-sectional area os $4 \times 10^4$ to $6 \times 10^4$ $m^2$
- Cross-sectional area increase 17-24x
- Median concentration after 3 mins is approximately 5% of initial concentration
- Wake-induced mixing duration is approximately 6 mins

### Vertical wind shear primarily influences horizontal spreading

Increasing vertical crosswind shear from 0 to 0.006 $s^{-1}$ increases plume width after six minutes from approximately 200 m to 600m. Its effect on vertical plume displacement is comparatively small. 

### Initial vortex circulation influences plume descent

Higher circulation produces faster initial descent and greater plume expansion. However, stronger vortices also break up earlier, partially compensating for the increased descent velocity. 

### Final plume structure is non-Gaussian vertically

The vertical tracer distribution is best represented by three Gaussian components corresponding to:
- Exhaust near the original cruise altitude
- A secondary-wake curtain connecting the upper and lower plume
- Exhaust remaining in the descended primary wake

### Validation

The authors compare EULAG predictions with NTMIX simulators and in-site aircraft measurements of nitrogen species behind an Airbus A319. Both comparisons show favorable agreement in plume displacement, dilution, and detrainment. 


### Main takeaway

Aircraft wake vortices, rather than ambient atmospheric turbulence, govern exhaust transport and dilution during first several minutes after emission. Atmospheric stratification is the dominant environmental parameter controlling how far emissions descend and how much material returns toward the original flight altitude. 

The paper provides quantitative plume dimensions and dilution behavior suitable for initializing larger-scale atmospheric dispersion models. 

## Important limitation

The study treats emissions as passive tracers. It establishes the fluid-dynamic mixing behavior but does not predict aerosol particle-size evolution, coagulation, condensation, or chemical transformation. 

## Aircraft exhaust plume quantification

They use LES to resolve the aircraft wake and Lagrangian tracer particles to characterize exhaust plume. 

The analysis can be understood in three stages:
- Simulate aircraft wake dynamics
- Track exhaust tracers
- Calculate plume statistics


### How are plume dimensions quantified ?

The authors characterize the plume using its spatial distribution in the plane perpendicular to the aircraft flight direction. The two primary dimensions are:
- Horizontal extent: How far exhaust spreads from the aircraft centerline.
- Vertical extend: How far exhaust spreads above and below the original flight altitude.

Because the exhaust distribution is highly nonuniform, there is no single sharply defined physical boundary separating the plume from ambient air. 

A useful mathematical description is the tracer concentration field $$ \mathcal{C}(y,z,t)$$
where $y$ is the lateral coordinate, $z$ is the altitude relative to the aircraft, and $t$ is time after emission. 

From this distribution, the plume can e characterized using its centroid and spatial extend. 

A key feature of this paper is that the vertical plume cannot always be represented adequately by a single Gaussain because of the distinct primary-wake and secondary-wake regions. 

### The paper's actual plume-area definition

The authors use a more direct grid-based approach in Eq. 9, page 2718. First they smooth the reconstructed tracer concentration field using a running mean. Then they identify all computational cells satisfying: $$\mathcal{C}(z,y,z) > C_{low}$$
with $\mathcal{C}_{low} = 10^{-3} m^{-3}$

The plume volume is $$ V(t) = \sum_{c > c_{low}} \Delta X \Delta Y \Delta Z $$
The average cross-sectional area is then $$A(t) = \frac{V(t)}{L_y}$$
where $L_y$ is the computational domain length along the flight direction, using papers's coordinate convention. 

### Plume dilution

The authors primarly quantify dilution using the evolution of tracer concentration and the growth of the plume cross-sectional area. 

### Concentration-based dilution

They initialize the passive tracer with a reference concentration $$C_0: 1 m^{-3}.$$
As the plume entris ambient air, tracer concentration decreases. They examine the probability distribution of conenrating values within the plume and calculate the median and mean concentrations. Only cells satisfying $C > C_{low}$ are included. 

One useful normalized quantity is $$ R_c(t) = \frac{C_{median}(t)}{C_0}$$
For reference simulation, the median concentration decreases to approximately 5% of its initial value after three minutes $$R_c(180s) \approx 0.05$$

Equivalently, the initial-to-medan concentration ratio is approximately 20. This is a concentration-based dilution measure, not necessarily the same as a bulk plume-volume dilution factor. 


### Area-based dilution

The second approach is to examine how rapidly the cross-sectional area grows. A useful derived quantity is: $$D_A(t) = \frac{A(t)}{A(0)}$$

where $A(0)$ is the initial cross-sectional area. 

This provides a measure of plume expansion. It should be distinguished from concentration dilution because the plume is spatially heterogeneous. 

The paper reports final corss-sectional areas of approximately $$A(360s) = 4 \times 10^4} - 6 \times 10^4$$ m^2. 

These values are specifically useful for developing effective dilution rates in simplified plume box models. 

### Other metrics

The paper goes beyond a single plume width or mean concentration. Its main diagnostics are summarized below:

- Plume volume: Sum of grid-cell volumes above concentration threshold
- Cross-sectional area: Plume volume divided by longitudinal domain length
- Vertical extent: Vertical spread of the tracer distribution
- Transverse extent: Lateral spread of the tracer distribution
- Plume centroid: Tracer-weighted vertical position
- Dilution: Concentration PDF, median, and mean concentrations
- Tracer distribution: Integrated one-dimensional profiles
- Spatial heterogeneity: Variation in tracer amount and vertical centroid along the flight direction
- Wake partitioning: Gaussian decomposition into cruise altitude, curtain, and primary wake regions

## Integrated tracer distributions

Equations 6-8, page 2718, define three one-dimensional distributions:

- Vertical: $$ \mathcal{C}_v(z) = \frac{1}{L_y} \int_{0}^{L_x}  \int_{0}^{L_y} \mathcal{C}(x,y,z) dydx $$
- Lateral: $$ \mathcal{C}_l(y) = \int_{0}^{L_x}  \int_{0}^{L_z} \mathcal{C}(x,y,z) dzdx $$
- Longitudinal: $$ \mathcal{C}_t(x) = \frac{1}{L_y} \int_{0}^{L_z}  \int_{0}^{L_y} \mathcal{C}(x,y,z) dydz $$

There expressions preserve the paper's notation, although the naming of the transverse and longitudinal profiles is somewhat unconventional. Importantly, these are integrated tracer-amount profiles, not simply local concentration profiles. 

The profiles allow the authors to identify how exhaust redistributes among the descending primary wake, the secondary-wake curtain, and the original cruise altitude. 


### Gaussian characterization of the plume

In Table 2, the authors fit the transverse distribution using a single Gaussain and the vertical distribution using three Gaussian components

The fitted parameters for the reference case are:

| Plume component | Normalization factor $\chi_i$ | Center $z_i$ (m) | Standard deviation $\sigma_i$ (m) |
|---|---:|---:|---:|
| Transverse | 1.0 | 0 | 42 |
| Vertical: Cruise | 0.5 | -13 | 31 |
| Vertical: Curtain | 0.2 | -100 | 40 |
| Vertical: Primary wake | 0.3 | -246 | 49 |


This is a useful results because it shows that approximately hold of the tracer is associated with the cruse altitude components, while the remainder is distributed between the curtain and descended primary wake in the fitted reference plume. 

The authors also calculate the vertical centroid explicitly using Equation 10:


$$
Z_c = \frac{\iiint z\,C(x,y,z)\,dx\,dy\,dz}{\iiint C(x,y,z)\,dx\,dy\,dz}
$$


They evaluate variations in this centroid along the flight direction to identify longitudinal plume heterogeneity. 



