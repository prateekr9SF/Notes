## Introduction

Aircraft contrails have become a common cloud form, often representing the only visual perturbation on an otherwise cloudless region of sky.  What is less readily apparent to the casual observer is that under some conditions contrails can grow, spread, and form what appears from the ground to be naturally occurring cirrus sheets representing significant cloud cover. 

Many effects have an impact on this problem-the aircraft emissions, chemistry, and contrail formation in the rapidly diluting exhaust plumes; effects of the aircraft downwash; ice microphysics and radiative properties; the state of the atmosphere within the flight corridors; atmospheric dispersion rate; etc.- and are being actively researched. 

As a part of this larger effort, we focus in this paper on one aspect of contrail development:whether the aircraft wake dynamics occurring from a few seconds to tens of minutes behind the aircraft can have any lasting effects on the resulting contrails. 

In the evolution of an aircraft contrail, it is convenient to identify four overlapping regimes:

During the first few seconds, the engine exhaust jets rapidly mix with ambient air and, for suitable atmospheric conditions, become supersaturated with repect to water and form a contrail. 

During the same period, the vorticity distribution shed from the wing rolls up into a pair of trailing vortices. The wake dynamics following this roll-up/jet regime are dominated by the interactions of the vortex pair. 

Typically in this stage the engine exhaust jets partly wrap into the vortex cores and partly detrain into a buoyant plume; the cortices fall and interact with each other through a mutual induction sinusoidal instability (Crow 1970) and with any ambient shear that is present, until they finally break up, typically within a few minutes. 

Given ambient conditions supersaturated with respect to ice, the contrail can grow as moist air mixes with the ice crystal rich exhaust plume. 

After vortex breakup,  positive buoyancy acquired from the hot engine exhausts and from the vortex pair falling through any ambient stratification can dominate the dynamics until the plume mixes sufficiently with the ambient air, typically within one or two $\text{Brunt--V\"ais\"al\"a}$ periods (~10-20 min). 

Finally, at later times, the plume dispersion is dominated by the interaction with the ambient atmosphere, via stratospheric turbulence, gravity waves, and shear. 

In this paper, we concentrate on the contrail evolution through the period following its initial formation until the wake motions induced by the aircraft downwash have decayed away-this is, from an age of a few seconds to tens of minutes. 

We employ LES to study the full 3D unsteady wake dynamics in detail during this time period, including a bulk ice microphysics parametrization for the contrail development. 

This approach is complementary to other recent simulations relevant to contrail development. These include studies of the contrail initiation in the early ket regime ( see Karcher et al 1996, Karcher 1998, Brown et al 1997), others with detailed 3D aircraft wake dynamics but only passive tracers for the engine exhaust (see Lewellen and Lewellwn 1996; Gerz and Ehret 1996l Gerz et al. 1998; Lewellen et al. 1998),.

The wake dynamics alone, ignoring the fate of engine exhaust products, has also been a significant area for research becasue of potential effects on closely following aircraft and resulting safety issue for takeoff and landing. 

A recent review of these efforts can be found in Spalart 1998; they include some large eddy and direct numerical simulations of the wake vortex dynamics (see Spalart and Wray 1996; Rombins and Delisi 1007; Corjon and Poinsot 1997).

The main concern of this is study is to investigate whether this early dynamics has any lasting effect on the contrails that persist and grow for long enough time periods to potentially have a climatological impact. 

Ultimate question: What are the most appropriate starting conditions for contrail studies after that decay of the aircraft wake ?

### Numerical model and domain

The LES code we employ for aircraft wake simulations was derived from an LES code developed primarily for boundary layer cloud modeling as discussed in Lewellen and Lewellen 1996. 

The primary challenge in these simulations is obtaining adequate resolution together with an adequate domain size. A grid spacing of a few percent of the wing span or less is required to resolve the trailing vortex cores and transport of te engine exhausts around and into them. 

On the other hand, line vortices have a sizable long range influence on the flow-field, so domain widths of several wingspans or more are required to minimize unwanted boundary interactions. 

We employ three devices to help to meet these conflicting demands:

1) A stretched grid spacing in the vertical and cross-stream directions to achieve fine spacing where it is needed within the wake while maintaining large domain sizes
2) Vertical tracking of the wake to ensure that the fine grid portion of the domain encompasses the falling wake vortices, and 
3) different grids (typically 4 or 5) for different segments of the simulations as the wake evolves and the optimum grid requirements change. 

These are nonethless, large computations, employing from 1 to 4.5 million grid points for different segments of the simulations presented here, and typically 6000-8000 time steps. 
![[Screenshot 2026-05-30 at 10.43.30 AM.png]]
### Simulation conditions

There is, of course, an enormous range of atmospheric conditions encountered by many different types of aircraft. We confine ourselves to a handful of simulations for fairly typical conditions, summarized below:

![[Screenshot 2026-05-30 at 10.43.30 AM.png]]

![[Screenshot 2026-05-30 at 10.43.51 AM.png]]

Consider first the aircraft-related conditions. We ahve chosen the B747 and B737 from the range of commerica aircraft because they represent common examples from diferent ends of that spectrum. 

We consider only cruise conditions in the upper troposhere where persistent contrails are most likely. 

For our initial conditions, we include a portion of the wake as if it were laid down instantanesouly within our domain. This is an appropriate approximation here given the rapid aircraft flight spaeed and out starting point a few secnds after the aircraft has past. 

Some properties of the wake are summarized in Table 1. The downward momentum imparted to the vortex pair supports the weight of the aircraft in level flight. Accordingly, the vortex separation, $b_0$, circulation about the vortices, $\Gamma$, aircraft mass, $M$, and flight speed, $U$, are related by $gM = \rho \Gamma b_0 U$. 

The initial formation of the contrial is a complex and not completely understood problem (see Karcher et al. 1996), which we make no attempy to treat here. 
At the few second point where we pick up the wake, the contrail is already formed if conditions are favorable (see Schumann 1996). 

We take the ice crystals, then, as given, with a distribution following that of  the engine exhausts and a total number density given by an effective ice crystal number emission index, $EI_{iceno}$, together with the fuel flow rate. 

To complete the initial conditions for our simulations, the aircraft wake is superimposed with an ambient atmospheric field, as described by Lewellen and Lewellen 1996. The atmospheric conditions we have chosen to keep fixed, listed in Table 1, are within the range appropriate for the upper troposphere; they coincide with the values used by Chlond 1998.

For the current simulations we chose what we could consider modest levels of turbulence for cruise flight conditions, with initial turbulent dissipation rates in the ambient fields or of order $1.5 \times 10^{-5} m^2 s^{-3}$. 

The principal atmospheric property varied in our simulations is that with the mist direct and dramatic effect on the aircraft contrial: the ambient relative humidity with respect to ice, $RH_i$. 

We confine ourselves to $RH_i > 100\%$ in order to obtain persistant cntrails, taking values from $102\% to 130\%$. 

![[Screenshot 2026-05-30 at 11.10.13 AM.png]]

Table 3 summarizes the grid employed for sample simulations for each aircraft. 

The choice of grid for a given segment of a simulation was correlated with the wake vortex dynamics then occurring in order to best apportion the limited number of grid points available given the physics had to be resolved. 

As the wake velocities decay and the contrail expands, less grid resolution is required, but the relatively fine grid must cover a larger volume. 

Accordingly, we interpolated the species and flow fields to new grids when it appeared beneficial during a simulation.

In several cases simulation segments were run both on the old and new grids and the results compared to conform that the coarser grids were still faitfully resolving the most importatn dynamics. 

Typically, the first grid was used when the vortex cores were tightest and the vortex evolution largely two-dimensional (varying little downstream), the second during the vortex linking and reconnection phase, the third as the vortex rings oscillate to expand significantly in the corss-tream direction before finally decaying, and the last grids as the  $\text{Brunt--V\"ais\"al\"a}$ sloshing of the wake and atmospheric turbulence dominates the dynamics. 

As discussed below, the basic wake decay via that Crow instability is periodic in the downstream direction. This periodicity must be commensuratew with the downstream domain size in our simulations and this influences the choice of domain size. 

For a given aircraft, there is considerable variability in the observed periodicity, dependeing on the wave and turbulence spectrum in the ambient atmosphere. It is not unusual to see a factor of two variation in period within a single contrail in the sky. 

Doubling or even quadrupling the downstream domain, doubles or quadruples the number of Crow periods relaizez within the domain but effects little if any change in the rate of wake dispersion, overall vertical and horizontal extent, wake lifetime, etc. Accordinly, in all the simulations here with the exception of A30b, we have relaized only a single poriod of the Crow instability within our domain for the first three segments of each simulation. 

## Results

### Review of basic wake decay mode
![[Screenshot 2026-05-30 at 11.37.37 AM.png]

![[Screenshot 2026-05-30 at 11.37.58 AM.png]]![[Screenshot 2026-05-30 at 11.37.37 AM.png]]Figures 1 and 2 illustrate some of the basic wake dynamics out of an age of 5 min for simulation A30b, a B747 with large ambient ice saturation. The wake is sampled as if it were being advected at a steady rate by a mean wind aligned with the contrail. 

The main features of the wake evolution can be observed here. 

Initially, the vortex pair descends rapidly. Perturbations of the vortices from the ambient atmosphere (and/or unsteady wing loading or jet turbulence) grow in a sinusoidal mutual inductance instability (the Crow instability). The early gorth of this instability is well understood. To a good approximation (as long as the ambient hsaer is not too large), we can view the wake as a pair of line vortices in an otherwise vorticity free field. 

The velocity field advecting each vortex can then be thought of a sa sum of two parts: the velocity field induced by the neighboring vortex (*mutual induction*), and that induced by itself (*self induction*). 

*Mutual induction* produces the rapid descent of the vortices at an initial velocity of $\Gamma/2\pi b_0$. if the vortices are pertubed sinusoidally, then this mutual induction drives the segments of the vortices that are clsoest together down the fastest. 

At the same time, however, the self induction arising from the perturbation of the vortex tends to rotate it about its axis in the opposite direction. The end effect is that the sinusoidal perturbation rotates neither clockwise nor counterclockwise but aligns itself in a plane at a $45^0$ angle to that containing the vortex pair, and its amplitude grows exponentially. 

The rate of growth depends on the wavelength of the perturbation as well as the vortex spacing and circulation (and to a lesser extent core size, axial velocity, etc). 

In a turbulent atmosphere the vortices see a superposition of sinusoidal perturbations and the instabilities for different wavelengths compete with one another. Those that are in the range of most rapid growth and have the largest initial perturbations eventually win out. 

The groth of the Crow instability proceeds until the vortices tough, reconnect, and form elongated vortex rings. These open up and then elongate in the cross-stream direction. 

During this entire evolution, the vortex cores are continually diffusing due to the smaller-scae atmospheric turbulence and interaction with the ambient stratification. 

At the turbulence elvels of the present simulation, the rings self-interact and finally disolve not long after their transverse oscillation. During their lift-time, the rings continue to drop, giving rise to the periodic series of puffs often seen in contrail evolution. 

In the present case, the descent of the vortex rings (or their remanats) continues until an age of approximately 300s with about half of the total wake descent (~400m) occuring after the pair initially touches at an age of about 100s. 

In general, the basic length and timescales for the Crow instability may be taken as the vortex separation, $b_0$, and the fall time $t_f = 2\pi b_0^2/\Gamma$.. 

The coherent wake dynamics does not end with dissoluton of the wake vortices. The positive buoyancy acquired by the vortex system's descent through the stratified atmosphere, drives a strong  $\text{Brunt--V\"ais\"al\"a}$ oscillation. In the absence of significant wind shear, we find that this oscillation drives the dominant turbulence, which mixes the wake plume until it damps, after one to three  $\text{Brunt--V\"ais\"al\"a}$ periods, to the level of the ambient atmospheric turbulence. 

The wake dynamics is easy to follow given the velocity and pressure fields from the simulation. It is much less clear from observations of condensation trails, for two reasons:


1) First, the engine exhausts do not all neatly follow the vortex cores. 
2) Second, the contrail ice is by no means a passive tracer; it has significant dynamics of its own. 

We consider these effects now in turn. At the large value of ice supersaturation of simulation A30b, the ice crystal number density behaves like a passive scalar originating with the engine exhausts. 

Early in the wake evolution, the exhausts follow one of three basic types of trajectories:

1) Some is captured within the trailing vortex cores where its subsequent mixing and dilution is suppressed. 
2) Some remains outside the vortex cores but within the ellipse of fluid descending with the vortex pair; this fluid mixes efficiently within the ellipse but only weakly with the fluid inside. 
3) Finally, some of the exhaust is not captured at all, following a trajectory outside of the ellipse of fluid as the vortices roll up, and is left behind at the flight level. 

The main factor determining the fractions of exhausts following each trajectory is its initial placement. 

We have examined this in simulations (not presented here) using passive tracers introducted in different locations. 

1) Exhausts originating near the wing tips were entirely captured with the vortex cores
2) For tail exhausts, somewhat more than half escaped the vortex system entirely, with the rest mixed across the ellipse of the descending fluid. 
3) Exhausts originating from the wing nearer to the fuselage (i.e. from the inboard engines of the B747 ) are mostly captured within the ellipse and vortex cores, with only a small fraction escaping entirely (although this fraction increases with increasing ambient turbulence or stratification). 

As the vortices fall, some exhausts from the outer edge of the ellipse are typically detrained to form a thon vertical curtain between the flight level and the vortices. 

Within the vortex cores, small axial pressure variations (due to ambient turbulence) can lead to strong downstream variations in exhaust concentrations-sometimes misrepresented as being due to vortex $breakdown* or *bursting*. 

