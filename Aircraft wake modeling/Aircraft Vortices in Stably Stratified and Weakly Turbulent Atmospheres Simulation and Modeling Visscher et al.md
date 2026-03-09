## Abstract

This study investigates the influence, on aircraft wake vortex behavior, of atmospheres that are stably stratified (neutral to very strong) and weakly turbulent, by means of large-eddy simulations at very high Reynolds number and on relatively fine grids. 

The atmospheric fields are first generated using large eddy simulations of forced and stratified turbulence reaching a statistically stationary state. 

A pair of counter rotating vortices, with relatively tight cores, is the put in the obtained fields and evolved. The evolution of the wake vortex topology, transport, and decay is analyzed in depth by measuring the wake vortex characteristics in all cross planes. 

The vortex transport and deformation are related to the [[Stratification]] and turbulence levels. Stratification combined with weak turbulence is seen to strongly affect the Crow instability development. Different decay mechanisms are identified, related to the interactions with the turbulence, the turbulent baroclinic vorticity, and or/between the vortices themselves. 

Finally, improved simplified models of vortex altitude evolutions and of vortex decay with two phases are proposed and calibrated on the present results. 

## Introduction

As a consequence of its lift, an aircraft generates a wake that, after roll up, forms a pair of counter rotating vortices with circulation $\Gamma_0$ and $-\Gamma_o$ , and separated by a distance $b_0$, that sink under their mutual influence. 

The wake vortex evolution is influenced by its environments:
	By atmospheric conditions such as wind, turbulence, and stratification
	By ground proximity

The aim of this investigation is to address the combined influence of the stable stratification and the turbulence of the atmosphere on the wake vortex behavior (transport and decay)


A relaistic representation of scuh a problem is a major challenge for various reasons. 

The vortices evolving in the atmosphere are at a Reynolds number $Re_{\Gamma} = \Gamma_{0}/\nu \approx 10^7$ , where $\nu$ is the kinematic viscosity. In that regime the viscous effects are completely negligible, except at very small scales. The numerical simulation of such a flow has to properly capture a broad range of turbulence scales:

	The vortex long-wavelength instability is roughly 8b0,, structures created by stratification effects have medium to short wavelengths from b0 to 0.1b0, and the core radius of the vortex is roughly 0.03-0.05 b0. 

The numeircal method used should be kinetic energy preserving an transport vortical structures with limited dispersion errors. The subgrid-scale model also has to presenrve the large-sto-medium scale dynamics; otherwise, the model would dissipate too quickly the most relevant vortical structures. 

The main influence of the stratification on the wake vortex behavior was first described and modeled by [[Scorer and Davenport]]. 

The wake vortex system is essentially contained in a Rankine-like oval, which is a closed contour in the 2-D stream function containing the vortex cores. At early stages of the flow, the vortex circulation and separation are essentially constant. 

The stratification of the atmosphere tends to reduce the sink volocity due to the buoyancy leainf to a rebound phenomenon. This behavior is well represented using [[Saffaman's Model]]

In the meantime, due to the horizontal temperature gradients created at the interface of the Rankine-like oval, baroclinic vorticity is generated around the vortices. 

For moderate stratification levels, the opposite sign borclinic vorticity is mostly created outside the Rankine-like oval pushing the vortices clsoe to each other and leading to an acceleration of the vortices. This acceleratio is taken into account in the simpified models of [[Crow]] and [[Scorer and Davenport]]

On the contrary, for higher stratification values, the baroclinic vorticity is generated principally below the vortices and tend to push the vortices away from each other. 

In all the cases, the simplified models are not able to mimic the wake vortex evolution for long times because they do not take into account any 3D effect. 

Two main instability types indeed develop in such flows within, respectively, short and long wavelength:

Short-wavelength instabilities are initiated in the baroclinic vorticity and significantly influence the vortex decay. For weak to moderate stratification levels, the elliptic shortwave instability development is enhanced due to the decrease in lateral separation distance. 

In a calm atmosphere without stratification, a long-wavelength symmetric sinusoidal instability develops in the wake vortices. The growth of this instability, known as Crow instability (first described by [[Scorer and Davenport 2]] and analyzed by [[Crow]], leads to a reconnection of the vortices generating vortex rings. 


The includence of the stratification on the Crow instability development was investigated experimentally at moderate $Re_{\Gamma}$, numerically, at low $Re_{\Gamma}$, using DNS and at moderate to high $Re_{\Gamma}$, using large-eddy simulations. Those studies highlight that relatively strong ambient stratification alters the growth of the Crow instability development. 

When the baroclinic vorticity advects the primary vortices toward each other (for lower stratification levels), it leads to a faster growth, while for high stratification levvels, it retards the growth and prevents significant vortex reconnection from every starting. Hence, the time of reconnection is decreased by stratification. 

Stable stratification has a great influence on the atmospheric turbunce. It leads to the formation of uasi-horizontal layers, often described as pancake structures. It also significantly affects the length scales and the spectra of the flow. The numerical investigation of stratified turbulence has been a subject of many numerical researches. 

## Current study

The objective of the present study is to investigate the influence of the combination of atmospheric stratification and turbulence on wake vortex behavior. In addition to the study of the short-wavelength instabilities induced by stratification and/or turbulence, this study also focuses on the influence of the atmospheric conditions on the long-wavelength Crow-type instability development. 

For that purpose, LES of wake vortices at very high Reynolds number are performed with various stratification levels. To investigate the influence of the atmospheric conditions, stratified turbulence fields are generated and supplemented to the two-vortex system. These fields are 3-D, non-isotropic, unsteady, and turbulent, so that prior LES are required to generate them. 

Five stratifications levels are investigated, frm neutral to very stable, and the associated turbulence levels is low. In addition, the effect of the ambient turbulence levels is investigated by studying an atmosphere with a turbulence level tuen times smaller, for a high and low stratification level, respectively. 