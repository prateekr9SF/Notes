

## 1. Governing Equation

For a passive tracer with concentration $C(\mathbf{x},t)$, the conservation equation is

$$
\frac{\partial C}{\partial t}+\nabla\cdot(\mathbf{u}C)=\nabla\cdot(\mathbf{K}\nabla C)+S
$$

where:
- $C$: tracer concentration (kg/m³)
- $\mathbf{u}$: atmospheric wind velocity (m/s)
- $\mathbf{K}$: effective turbulent diffusivity tensor (m²/s)
- $S$: source or sink (kg/m³/s)

For incompressible flow, $\nabla\cdot\mathbf{u}=0$:

$$
\frac{\partial C}{\partial t}+\mathbf{u}\cdot\nabla C=\nabla\cdot(\mathbf{K}\nabla C)+S
$$

Advection transports the plume with the wind, while turbulent diffusion spreads it relative to its mean trajectory. The diffusivity must represent unresolved transport, avoiding double counting when turbulent motions are explicitly resolved.

## 2. Advection and Diffusion

For uniform wind:

$$
\mathbf{x}_c(t)=\mathbf{x}_0+\mathbf{U}t
$$

For constant diffusivity in each direction:

$$
\sigma_i^2(t)=\sigma_{i,0}^2+2K_i t
$$

Thus plume standard deviation grows as $\sqrt{t}$ in the idealized diffusive regime.

## 3. Gaussian Plume Model

The Gaussian plume model describes a continuous, steady release under approximately stationary meteorological conditions.

$$
C(x,y,z)=\frac{Q}{2\pi U\sigma_y\sigma_z}\exp\left(-\frac{y^2}{2\sigma_y^2}\right)\left[\exp\left(-\frac{(z-H)^2}{2\sigma_z^2}\right)+\exp\left(-\frac{(z+H)^2}{2\sigma_z^2}\right)\right]
$$

where:
- $Q$: continuous mass release rate (kg/s)
- $U$: mean wind speed (m/s)
- $H$: release height (m)
- $\sigma_y,\sigma_z$: lateral and vertical dispersion parameters (m)

The second exponential accounts for reflection at an idealized impermeable ground boundary. For a stratospheric release far from the ground, it may be unnecessary.

Limitations:
- Assumes approximately stationary wind and turbulence.
- Does not naturally resolve complex shear-induced deformation.
- Uses a prescribed Gaussian concentration distribution.
- Does not independently predict aerosol chemistry or microphysics.

## 4. Gaussian Puff Model

A Gaussian puff represents an instantaneous release of finite mass $M$.

$$
C(\mathbf{x},t)=\frac{M}{(2\pi)^{3/2}\sigma_x\sigma_y\sigma_z}\exp\left[-\frac12\left(\frac{(x-x_c)^2}{\sigma_x^2}+\frac{(y-y_c)^2}{\sigma_y^2}+\frac{(z-z_c)^2}{\sigma_z^2}\right)\right]
$$

For uniform wind and constant diffusivity:

$$
x_c=x_0+Ut,\qquad \sigma_i^2=\sigma_{i,0}^2+2K_i t
$$

A continuous release can be represented by a succession of Gaussian puffs. Puff models are useful for transient releases and relatively inexpensive ensemble forecasts, but Gaussian shape assumptions can become restrictive in strongly sheared or heterogeneous flows.

## 5. Lagrangian Particle Dispersion

Instead of solving for concentration on an Eulerian grid, a Lagrangian model tracks computational particles or parcels.

$$
\frac{d\mathbf{X}_p}{dt}=\mathbf{U}(\mathbf{X}_p,t)+\mathbf{u}'_p(t)
$$

where $\mathbf{U}$ is the resolved or mean velocity and $\mathbf{u}'_p$ represents unresolved turbulent fluctuations.

A simple stochastic random-walk model is

$$
d\mathbf{X}_p=\mathbf{U}\,dt+\sqrt{2K}\,d\mathbf{W}_t
$$

where $\mathbf{W}_t$ is a Wiener process.

For constant isotropic diffusivity:

$$
\operatorname{Var}(X_i)=2Kt
$$

For spatially varying diffusivity, additional drift terms are generally required to recover the intended Eulerian transport equation.

### Connection to StratoPlume

In a frozen RANS velocity field, particles respond to resolved spatial velocity gradients, their initial conditions, inertia, and gravity. However, they do not experience the time-dependent turbulent fluctuations removed by Reynolds averaging.

A stochastic dispersion model or time-resolved turbulent velocity field is needed to represent that missing transport.

For sufficiently small sulfate aerosols, particle relaxation times may be short enough to justify passive-tracer approximations, while settling and slip corrections can remain relevant over long durations.

## 6. Atmospheric Stability and Anisotropic Dispersion

Atmospheric turbulent diffusion is often anisotropic. A simplified diagonal diffusivity tensor is

$$
\mathbf{K}=\begin{bmatrix}K_x&0&0\\0&K_y&0\\0&0&K_z\end{bmatrix}
$$

In a stably stratified atmosphere, buoyancy suppresses vertical turbulent motions. Frequently:

$$
K_z\ll K_x,\ K_y
$$

The plume can spread horizontally while remaining vertically confined.

However, vertical wind shear, gravity waves, resolved vertical motion, and differential advection can still produce substantial plume deformation.

## 7. Quantifying Plume Dilution

Important diagnostics include:
- Plume centroid: mass-weighted mean position.
- Plume variance: spatial spreading around the centroid.
- Peak concentration: maximum local tracer concentration.
- Dilution factor: reference concentration divided by current concentration.
- Entrainment rate: rate of ambient-fluid incorporation.
- Effective diffusivity: transport coefficient inferred from spreading.
- Concentration variance: spatial intermittency and inhomogeneity.

For total tracer mass $M$:

$$
M=\int_\Omega C\,dV
$$

The mass-weighted centroid is

$$
\mathbf{x}_c(t)=\frac1M\int_\Omega\mathbf{x}C\,dV
$$

The directional plume variance is

$$
\sigma_i^2(t)=\frac1M\int_\Omega(x_i-x_{c,i})^2C\,dV
$$

Under idealized diffusion-dominated spreading:

$$
K_{i,\mathrm{eff}}=\frac12\frac{d\sigma_i^2}{dt}
$$

This inference is not generally valid in sheared or inhomogeneous flows because resolved differential advection can also increase plume variance.

Plume spreading is not identical to irreversible molecular mixing: stretching and filamentation can increase spatial extent without complete homogenization.

## 8. Interview Questions

1. How would you predict a tracer plume's position and dilution 48 hours after release?
2. When would you use Eulerian rather than Lagrangian transport?
3. How would you incorporate unresolved turbulence into particle tracking?
4. How would you estimate effective diffusivity from trajectories or measurements?
5. How would stable stratification and vertical wind shear affect dispersion?

## 9. Example Interview Answer

**Question:** Suppose we release a tracer from a stratospheric balloon and need to predict its location 48 hours later. What approach would you use?

I would use time-dependent three-dimensional meteorological forecast winds to drive a Lagrangian particle or puff dispersion model. I would account for unresolved turbulence using a stochastic dispersion parameterization appropriate for stable stratification.

I would run an ensemble varying meteorological forecasts, release conditions, and dispersion parameters to quantify uncertainty in plume position, extent, and concentration.

Where near-field release physics are important, I would use higher-fidelity plume-resolving simulations to establish effective initial plume dimensions, dilution rates, and source terms for the regional transport model.

Finally, I would compare predicted plume locations and concentrations against balloon or airborne tracer observations and use discrepancies to assess forecast skill and model limitations.