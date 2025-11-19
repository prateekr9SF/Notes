Reynolds stresses arise when we decompose a turbulent flow field into mean and fluctuating components. They represent the moment transport caused solely by turbulent fluctuations, not my the mean flow. 

### Reynolds decomposition

Any instantaneous velocity component $u(x,t)$ is written as:

$$u(x,t) = \overline{u}(x) + \tilde{u}(x,t)$$
$$v(x,t) = \overline{v}(x) + \tilde{v}(x,t)$$
$$w(x,t) = \overline{w}(x) + \tilde{w}(x,t)$$


where $\overline{u}$ is the mean velocity and $\tilde{u}$ is the turbulent fluctuation around the mean.

When we substitute these into the momentum equation and aveage in time, nonlienar terms like

$$ uu, uv, uw$$
 produce averages of products of fluctuations:
$$ \overline{\tilde{u}, \tilde{u}},\overline{\tilde{u}, \tilde{v}}, \overline{\tilde{u}, \tilde{w}}$$
These terms remain even after averaging and act as additional stresses. 


## Reynolds Stress tensor

The Reynold stress tensor $\tau_{ij}^R$ is defined as:

$$ \tau_{ij}^R = \rho \overline{\tilde{u}_i \tilde{u}_j}$$

Thus, the tensor components are:

$$ \tau_{xx}^R = \rho \overline{\tilde{u}^2}$$

$$ \tau_{yy}^R = \rho \overline{\tilde{v}^2}$$

$$ \tau_{zz}^R = \rho \overline{\tilde{w}^2}$$
$$ \tau_{xy}^R = \rho \overline{\tilde{u}\tilde{v}}$$
$$ \tau_{xz}^R = \rho \overline{\tilde{u}\tilde{w}}$$

$$ \tau_{yz}^R = \rho \overline{\tilde{v}\tilde{w}}$$

These look mathematically like shear and normal stresses but their origin is statistical and not viscous. 

## Physical meaning

In turbulent flows, fluid parcels carry momentum as they more around. This random mixing transports momentum more effectively than molecular viscosity. 

## Relevance to aircraft wakes

Reynolds stresses are central to understanding, predicting, and modeling aircraft wakes, especially the evolution and decay of the wingtip vortex pair. The breakdown of aircraft wakes is governed more by turbulent momentum transport (Reynolds stresses) than my molecular viscosity. 

## Wake turbulence decay is dominated by turbulent momentum transport

Immediately behind an aircraft, the wake consists of a pair of string, counter-rotating vortices. Their initial structure is largely inviscid, but their decay is not controlld by molecular viscocity. Instead, it is controlled by turbulent diffusion, with is mathematically represented by Reynolds stresses:

$$ \tau_{ij}^R = - \rho \overline{\tilde{u}_i\tilde{u}_j}$$

The turbulent fluctuations mix momentum between the vortex cores and the surrounding flow, gradually weakening the vorticity. 

## Reynolds stresses govern vortex merging, wandering and instability

In the far wake, instability models such as
	Crow instability
	Elliptic core instability
	Short-wave modes
	Core wandering (meandering)

all grow due to exchanges of momentum driven by correlated velocity fluctuations.  These exchanges are Reynolds stresses.  The instability growth rate often depends on the turbulent shear stress:

$$-\rho \overline{\tilde{u}\tilde{w}}$$
and 

$$-\rho \overline{\tilde{v}\tilde{w}}$$



These terms redistribute axial momentum and azimuthal vorticity across the vortex core. 



