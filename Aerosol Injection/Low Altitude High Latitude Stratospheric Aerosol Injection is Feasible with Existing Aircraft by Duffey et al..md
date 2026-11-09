
## TL;DR

Main takeaway: SAI at approximately 13 km altitude and 60N/S is technically plausible using existing large commercial aircraft, but it is approximately three times less efficient at producing global cooling that conventional high-altitude SAI

### Key findings

1. Exiting aircraft could potentially perform SAI. Modified B777F aircraft could inject $SO_2$ at approximately 13 km, avoiding the need to develop specialized aircraft capable of reaching 20 km. 
2. High latitudes are preferable at low altitudes. Below approximately 14 km, injecting at higher latitudes produces greater global aerosol depth because the tropopause is lower. 
3. Seasonal injection improves efficiency. Injecting at 60N/S during local spring and summer produces approximately 39% greater radiative forcing that year round injection at the same altitude and latitude, for equal annual $SO_2$ mass. 
4. Aerosol lifetime is the dominant factor. Low-altitude injection produces a smaller sustained sulfate aerosol burden because of shorter atmospheric residence times and differences in $SO_2$ to $H_2SO_4$ conversion. 
5. Cooling is concentrated toward the poles: High latitude injection produces a more polar distribution of radiative forcing, with less effective cooling in tropical regions. 
6. There are significant environmental trade-offs. The larger $SO_2$ quantities required increase potential side effects, including sulfate deposition and particle exposure. 

### Quantitative comparison

Estimated annual $SO_2$ injection required for 1C global cooling
	Low altitude, 13 km 60 N/S: 21 Tg (Spring/summer injection)
	High altitude, 20 km 30 N/S ( Year-round injection)

- Low-altitude strategy achieves approximately 35% of the cooling efficiency of the high-altitude strategy. These are model-based estimates, not directly simulation multidecadal cooling outcomes. 

### Comprehensive summary (verbatim)


We focus here on the low altitude, high latitude region of the possible deployment space. The choice is motivated by consideration of technical constraints for deployment  by aircraft in short-to-medium term (i.e. years to decades). 

Most of the simulations of SAI to date have used injection at altitudes of at least 18 km, since this altitude is required to be several km clear of the tropical/equatorial tropopause. 

Relative to these altitudes, injection at 13 km would represent a step change reduction in difficulty because at this height existing commercial jetliners such as the Boeing 777F would be well-suited for delivery of large payloads (> 100 tonnes) . 

Above 13 km, technical barriers to SAI deployment increase with injection altitude. The certified service ceiling for various modern jetliners is close to 13 km and how, it at all, these aircraft could be used to safely deploy beyond this certified ceiling is unclear. 

Business jets, such as the Gulfstream G600, could deploy up to approximately 15.5 km (Keith & Smit, 2024), although with substantially smaller payloads (Smith, Bhattari, MacMartin, et al 2022). 

For injection of climate-relevant payloads above around 15.5 km, development of novel aircraft would be required (Smith and Wagner 2018). 

## Methods

### Climate model

We run an ensemble of SAI simulations in the coupled earth system model UKESM1 (Sellar et al., 2019)

The simulated stratospheric sulfate aerosol evolution in this atmospheric model has been compared with observations following volcanic eruptions and, while imperfect, shows reasonable accuracy. 

### Simulation design
![[Screenshot 2026-11-03 at 11.01.34 AM.png]]
Our simulations each inject 6 Tg of $SO_2$ per year at a constant rate of two injection locations at the same attitude and altitude in both the Northern and Southern hemispheres, to give a total injection magnitude of 12 Tg $SO_2$ per year in all cases. 

The injection altitudes are selected to sample the range of heights between 12 and 20 km, with additional simulations at model levels closest to 13 and 15.5 km, the two heights associated with upper limits of large jetliners, such as the Boeing 777, and business jets, such as the Gulfstream G650 (Keith and Smith, 2024), respectively. 

The total injection of 12 Tg $SO_2$  per year is chosen to be the same order of magnitude as the $SO_2$ injected during the eruption of Pinatubo in 1991, and would generate around $1.5^o$ C global cooling in UKESM1, if injected at 21 km altitude across several tropical latitudes. 


Specifically, we simulate 35 annually constant injection scenarios which inject $SO_2$ at each combination of the following five latitudes and seven altitudes: 30.625, 40.625, 50.625, 60.625, 70.625; and 12.3, 12.9, 14.1, 15.4, 16.0, 18.0, 20.2 km. 

Where the values give me the center of the grid cells in each case. These injection locations were chosen to sample the space near to and above the tropopause from the mid to high latitudes. 

The modeled tropopause height in UKESM1, and in the ERA5 reanalysis product, is also shown in Fig. 1. 

The dynamical definition is the more appropriate metric of tropopause metric of tropopause height in the polar winter, but we show only the WMO thermal definition for UKESM here. 

We do not here investigate the dependency of our results on injection longitude; all simulations inject at the longitude of the Greenwich Meridian. 

Additionally, we also simulate a smaller number of seasonal injection strategies. We run four seasonal strategies with injection at 13 km-$60^o$ in spring summer, autumn and winter, with injection in the same local season in both hemispheres. 


The mean AOD pattern under these simulations is shown in S1. We find that the global mean AOD by the second year is equal to the mean of the final 20 years of these simulations, to within one standard deviation of the inter-annual variability. 

As a result, and in line with previous studies we find that assessing AOD in the second year of our deployment is sufficient to adequately capture the variation between scenarios in the expected steady-state AOD under sustained deployment. 

## Results

### Aerosol Optimal Depth

At a given latitude of injection, mean-state AOD at that latitude increases approximately linearly with the altitude of injection. 

As expected, given the lower local tropopause, injection at higher latitudes generates a larger local AOD for a given altitude of injection. This appears to be mostly a result of the fact that tropopause height is lower at the higher latitude; if we instead measure height relative to the local mean tropopause, this variation in local AOD with injection latitude is largely removed. 

For the global mean AOD, the picture is more complex. The rate of increase in global AOD with injection altitude is larger for lower latitude injection. 

We attribute this to more favorable stratospheric circulation at lower latitudes due to injecting further from the dominant tropospheric sink in the mid latitudes. 

While at altitudes below around 14 km, high latitude injection maximizes global mean AOD (and aerosol lifetime, see Figure S4 in supporting information S1), this is reversed at high altitudes. 

At 18 km altitude, injection at 30N/S increases the resulting global mean AOD by around 60% relative to injection at 60N/S. The contributions to variation in AOD between strategies, including from particle lifetime, conversion efficiency of $SO_2$ to $H_2SO_4$ , and particle size distributions, are assessed in Section 3.3.

![[Screenshot 2026-11-03 at 11.17.46 AM.png]]

 Considering the latitudinal and seasonal variation in AOD, several features emerge. First AOD peaks poleward of the injection latitude, with little change in AOD at the equator in all cases.  Despite this, there is equator-ward aerosol transport, which is larger for higher altitude injection. 

The consequences of this for the degree of polar concentration of the forcing distribution are explored below. 

Second, the AOD distributions are broadly symmetric between the two hemispheres after accounting for local season.  However, Supporting information S1 shows that the Northern Hemisphere AOD is higher than the Southern Hemisphere AOD for most (hemispherically symmetric) injection locations. 

The hemispheric asymmetry in mean AOD is largest for injection at both high altitude and high latitude, where it can exceed 50%. 

Third, for low-altitude high latitude injection, there is a strong seasonal signal in the AOD field despite annually consistent injection. 

Aerosol optical depth is strongly peaked in local summer in the polar regions for low altitude injections. This is likely due to the lack of OH radical in the polar winter stratosphere, which requires sunlight to form, and which is itself required for the oxidation of $SO_2$ into $H2_SO_4$. 

This is particularly important given that these low-altitude high latitude strategies have aerosol lifetimes well below 1 year. 

With higher altitude injection (at higher latitudes) the peak in AOD is delayed into local autumn/winter. 

The change in AOD under seasonal strategies injecting at 13 km-$60^o$ is shown in Figure S7 in supporting information S1. 

We see that injection during local spring produces the largest AOD, with AOD growing during the first 6 months of the year and reducing in the second, in the Northern Hemisphere. 

Finally, as either the altitude or latitude of injection decrease, an increasing fraction of the aerosol burden and AOD is found in the troposphere rather than the stratosphere. 

## Radiative forcing

The magnitudes of both the negative shortwave and positive long wave direct aerosol radiative forcings increase with injection altitude at all latitudes of injection, as shown in the Figure below:

![[Screenshot 2026-11-03 at 12.18.40 PM.png]]

Forcing here refers to the instantaneous direct aerosol radiative forcing. Unlike effective radiative forcing, it does not include adjustments, such as changes in clouds. 

Low altitude SAI, with injection at 13 km and $70^o$ generates an instantaneous global mean aerosol radiative forcing of -0.6 $W/m^2$ in the second year of deployment, approximately 26% as large as the -2.3 $W/m^2$ forcing of a 20 km-$30^o$ cases. 

Injection in spring and summer results in greater forcing for a given injection mass than the annually constant strategy, for both 30N/S and 60N/S injection, but the size of the change relative to annual deployment is larger for the $60^o$ injection case, as expected given the greater seasonality of insolation at higher latitudes. 

Injection at 13 km-60 during spring and supper only has an annual mean forcing 39% larger than annually constant injection for the same total magnitude injected per year. Whereas with injection at 15.4 km-30, spring/summer injection generates only a 26% larger forcing that annually constant injection. These values can be compared with the approximately 50% increase in global cooling efficiency for spring-only injection with a 60 strategy at 15 km altitude in another model, CESM2-WACCM, as reported by Lee at al. 

The altitude at which annually constant high-latitude deployments cease to be more forcing efficient that low latitude deployments is around 13.5 km, which is approximately 1 km lower than equivalent altitude for the AOD field -> compare figures 4c-d. 

The reduced altitude in this case can be understood as due to the additional factor of annual mean insolation, which peaks at the equator and thus results in greater forcing per unit AOD for an aerosol burden at lower latitudes. 

The relative strength of long wave absorption opposing the shortwave scattering increases as injection altitude increases. We attribute this to the larger aerosol size achieved given a longer lifetime, for higher injection altitudes; the distributions of aerosol effective radius under our simulations are shown in Fig S10 in S1. 

This size effect acts as a negative feedback on the increased forcing efficiency with a higher injection altitude, which offsets some of the gains from the increased burden. *We note that our analysis includes only the aerosol direct effect on radiation (scattering and absorption)*. It excludes aerosol indirect effects, which also contribute to the variation in relative strengths of the long wave and shortwave forcings with injection location. 

![[Screenshot 2026-11-03 at 12.42.12 PM.png]]


The zonal mean forcing distributions for the 13 and 20 km cases are shown in Fig. 5. We see that with higher latitude injection, the resulting forcing is more polar. 

![[Screenshot 2026-11-03 at 12.46.53 PM.png]]

Unlike the AOD distributions, the forcing peaks equator-ward of injection for the 60N/S and 70N/S cases, since forcing also depends on the spatial pattern of insolation and underlying albedo. 

Additionally, once accounting for the area per degree latitude, the dominance of forcing in absolute energy terms from regions well equator-ward for the injection latitude becomes more apparent (5c-5d).

### Decomposing the variation in Forcing efficiency

Following Kelinschmitt et al (2018), we can decompose the variation i direct aerosol radiative forcing across our strategies into factors which can be associated with different physical mechanisms.

We express the forcing per injection as a product of four factors:

$$ \frac{Forcing}{Injection}  = \frac{H2SO4-burden}{injection} \times \frac{AOD}{H2SO4-burden} \times \frac{SW forcing}{AOD} \times \frac{Total-forcing}{SW forcing} $$

All terms above represent global means.  The terms on the RHS represent factors which we associate primarily with, in turn: 
	(a) aerosol lifetime and conversion efficiency of $SO_2$ to $H_2SO_4$ 
	(b) Aerosol size distribution
	(c) Aerosol seasonal and spatial distributions

Broadly, the first term (a), the $H_2SO_4$ burden accounts for the conversion of $SO_2$ into sulfate aerosols and their subsequent lifetimes, while the remaining three terms (b,c and d) collectively account for aerosol spatial, seasonal, and size distributions. 

#### Key findings

- Injection at higher altitude increases aerosol lifetime and thus total $H_2SO_4$ burden at all injection latitudes. At altitudes below around 14 km, higher latitude injection weakly increases lifetime and thus aerosol burden because of the lower tropopause. Whereas at altitudes above this threshold, lower latitude injection increases the aerosol burden due to a combination of the more favorable stratospheric circulation and/or greater efficiency in oxidising $SO_2$ into $H_2SO_4$. 

- AOD per unit aerosol burden falls for low altitude injection at low latitudes. We attribute this to the very small aerosol size in this case (effective radius well below 100 mm), which produces little scattering per unit aerosol volume. At higher injection altitudes, AOD per unit burden varies more slowly, but peaks for the 30-16 km strategy. 

- Shortwave forcing per unit AOD decreases with increasing injection latitude. This is becasue higher latitude stratgies result in greater aerosol burden at high latitudes where annual mean insolation is lower and underlying albedo is higher. Second shortwave forcing per unit AOD also decreases with altitude. This is caused by the increasing particle size with higher altitude injection. Larger particles will have proportionally greater contribution of absorption to their AOD, that is, a lower Bond albedo, and thus smaller shortwave forcing per unit AOD. 

- Total forcing per unit shortwave forcing decreases with injection altitude. This is because the longer lifetime of higher altitude injected material results in larger particles on average, which have greater longwave absorption. 


Of the four factors above, the greatest variation across the injection strategy space is due to variation in aerosol burden, suggesting that the largest cause of reduced forcing efficiency for low altitude-high latitude injections i reduced aerosol production and lifetime (and so burden).

For example, taking the 13km-60 strategy, relative to the 12 km-30 strategy as reference, we find that the ratio of equations gives 0.25 forcing ratio. 

The relative forcing efficiency of 25% for the 13 km-60 strategy is produced by a large reduction in the overall aerosol burden accompanied by a decrease in shortwave forcing per unit AOD owing to the more polar aerosol distribution, partially offset by the small aerosol size of this strategy which produces increases in both the AOD per unit aerosol burden and the total forcing per unit shortwave forcing. 

## Contrasting High-Altitude-Subtropical and Low-Altitude Stratospheric Aerosol Injection

Taking the 13 km-60 strategy with seasonal injection limited to the local spring and summer to represent low altitude SAI, we now contrast this strategy with more conventional high-altitude-subtropical SAI, which we define as annually constant injection at 20 km-30. 

We estimate that low-altitude SAI achieves 35% of the global cooling efficiency of the high altitude-subtropical strategy.  This translates to an estimated injection magnitude of 21 Tg $SO_2$ to achieve 1C global cooling in the low-altitude case, as opposed to 7.6 Tg $SO_2$ for the same cooling with high-altitude-subtropical injection. 

Repeating the decomposition of forcing variability from earlier, the ratio of Eq. 6 between the low-altitude case and the high-altitude-subtropical case is 0.35. 

Comparing this to the earlier ratio, we see that the spring/summer seasonal injection strategy at 13 km-60 achieves a greater forcing that the annually constant strategy at this location because of a combination of increases in aerosol burden, AOD per burden, and, in particular, shortwave forcing per AOD. 

The increase in aerosol burden for the spring/summer strategy is caused by one of both of circulation (more favorable dynamics) or chemistry (i.e., more efficient oxidation of $SO_2$ into $H_SO_4$). 

![[Screenshot 2026-11-03 at 4.08.36 PM.png]]

Fig. 8 shows the zonal and annual variation in forcing for the two injection strategies. Out low-altitude strategy results in a more polar and, in the mid latitudes, a more seasonal distribution of radiative forcing. But the forcing is by no means restricted to the polar regions, despite injection at 60. 

At high latitudes, the seasonality of injection and the seasonality of forcing are not tightly coupled. 