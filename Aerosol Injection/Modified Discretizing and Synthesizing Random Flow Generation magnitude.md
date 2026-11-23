## Paper title

A Time and Space Correlated Turbulence Synthesis Method for Large Eddy Simulations

## Authors
Castro and Pax (2013)

## Central Idea

The paper introduces Modified Discretizing and Synthesizing Random Flow Generation (MDSRFG), a method for generating physically representative turbulent velocity fluctuations at the inlet of Large Eddy Simulations (LES). 

The central problem is that LES requires realistic turbulent inflow conditions. Simply imposing a mean velocity field or uncorrelated random fluctuations does not adequately reproduce the statistical characteristics of turbulence. 

The authors propose a synthetic turbulence generator that reproduces:
- Prescribed turbulent kinetic energy and velocity fluctuations
- Anisotropic turbulent intensity
- Target turbulent energy spectra
- Spatial correlations between velocity fluctuations. 
- Temporal correlations and associated turbulence time scales.

The key contribution is improved control over turbulence statistics without requiring an expensive precursor LES simulation.

## What is new compared with previous methods ?

The method build on the Random Flow Generation (RFG) approach of Smirnov et al. (2001) and the DSRFG approach of Huang et al. (2010)

The details are as follows:

- Feature: Prescribed energy spectrum: DSRFG (Yes) -- MDSRFG (Yes)
- Feature: Anisotropic turbulence: DSFRG (Yes) -- MDSRFG (Yes)
- Spatial correlation: DSRFG (yes) -- MDSRFG (Yes)
- Adjustable temporal correlations: DSRFG (Limited) -- MDSRFG (Yes)
- Correct energy under spectral refinement: DSRFG (No) -- MDSRFG (Yes)
- Computational complexity -- DSRFG (O(MN)) -- MDSRFG (O(MN))

The authors identify an important mathematical deficiency in DSRFG: the synthesized turbulent kinetic energy does not converge to the prescribed value as the spectral discretization is refined. 

MDSRFG corrects this through revised Fourier-mode amplitudes that account for the spectral interval $\Delta k$ . It also introduces a dimensionless parameter, $s_0$, to control temporal correlation. 

## How does this method work ? The broader picture

The turbulent velocity field is constructed as a superposition of randomly generated Fourier modes: $$u'_i(x,t) = \sum_{m=1}^{M} \sum_{n=1}^{N} [p_i^{m,n} cos(\theta_{m,n}) + q_i^{m,n} sin(\theta_{m,n})]$$
where the phase is $$\theta_{m,n} = \tilde{K}^{m,n} \cdot \tilde{x} \frac{\omega_{m,n}t}{x_0}$$

Here: 
- $M$ is the number of discretized spectral intervals.
- $N$ is the number of random samples per interval
- $p_i^{m,n}$ and $q_{i}^{m,n}$ control the fluctuation amplitudes.
- $\tilde{K} ^{m,n}$ determines the spatial structure.
- $s_0$ controls the temporal evolution. 

The amplitude coefficients are constructed from the prescribed directional energy spectra and include the spectral interval $\Delta k_m$.

Two parameters are especially important:

Spatial scale parameter, $L_s$: controls the spatial correlation of the generated turbulence. 

Temporal correlation parameter $s_0$: Controls how rapidly the synthesized velocity fluctuations evolve in time. 

The paper investigates $s_0$ values between approximately 0.75 and 1.5


## How is the method validated ?

The authors perform three main investigations

### Test 1: Synthetic anisotropic turbulence: 

The method is tested against prescribed von Karman spectra, using turbulence intensities of 8%, 16%, and 24% in the three velocity directions. It reproduces the target spectra and improves energy convergence under spectral refinement. 

### Test 2: Swirling flow through a conical diffuser

At $Re:2.08 \times 10^6$, MDSRFG produces inlet turbulence statistics in good agreement with experimental measurements and supports the development of realistic vortex structures

### Test 3: Flow around an Ahmed body

At approximately $Re:1.7 \times 10^6$ , the authors investigate wake unsteadiness, fluctuating aerodynamic forces, and surface pressure. The results demonstrate that the prescribed inlet turbulence significantly influences the downstream LES solution. 

## Important Quantitative result

- Component: u' -- Target: 0.236 m/s -- DSRFG 0.443 m/s -- MDSRFG 0.222 m/s
- Component: v' -- Target: 0.472 m/s -- DSRFG 0.904 m/s -- MDSRFG 0.441 m/s
- Component: w' -- Target: 0.708 m/s -- DSRFG 1.223 m/s -- MDSRFG 0.627 m/s

MDSRFG substantially improves agreement with the prescribed turbulence intensities, while the original DSRFG method over-predicts them. 

The authors also demonstrate in Table 3 that MDSRFG's velocity variance approaches the target as the frequency discretization is refined, whereas DSRFG does not. 

## Relevance to RANS-to-LES turbulence initialization

This is particularly relevant to constructing turbulent inflow conditions from a previously computed RANS field. 

The authors explicitly state that the anisotropic turbulence conditions can be obtained from a prior RANS simulations or experimental measurements. 

A potential RANS-to-LES workflow based on this method is:

- RANS solution for mean velocity and turbulence statistics
- MDSRFG turbulence synthesis to generate spatially and temporally correlated fluctuations
- LES inflow velocity: $u(x,t) = \overline{U}(x) + u'(x,t)$
- LES evolution to resolve turbulent structures and downstream flow development. 

This is an interpretation of how the method could be integrated into a RANS-to-LES workflow not a complete RANS-to-LES coupling procedure demonstrated in the paper. 

Importantly, the authors emphasize that synthetic turbulence acts as a perturbation generator, allowing LES to develop physically resolved turbulence.  The synthetic field itself is not necessarily a dynamically equilibrated turbulent flow. 

## Limitations

The method has several important limitations:

- It reproduces prescribed statistical properties but does not guarantee that the generated field is dynamically consistent with Navier Stokes equations. 
- The spatial and temporal correlation parameters must be selected to match the target flow.
- The authors validate the approach primarily for incompressible, high Reynolds-number engineering flows. 
- The paper does not demonstrate a complete RANS-to-LES transition for a developing aircraft wake. 



## A deeper dive into perturbation generator

The central idea is that a turbulent velocity field can be approximated as a superposition of many oscillatory velocity fields, each representing a different spatial scale and contributing a prescribed amount of turbulent kinetic energy. 

### What are we trying to construct ? 

Suppose we have a mean velocity field obtained from RANS: $$\overline{U}(x,t) = [\overline{U}, \overline{V}, \overline{W}]$$

RANS provides the mean flow, but LES needs time-dependent velocity fluctuations to represent the resolved turbulent motions. 

We therefor construct $$u(x,t) = \overline{U}(x,t) + u'(x,t)$$
where $u'$ is a synthetically generated perturbation field. 

Ideally, these fluctuations should satisfy several statistical constraints:

#### Zero mean:
	$$<u_i'> = 0$$
#### Prescribed velocity variances:

$$ <u'^2_i> = \sigma_i^2$$

#### Prescribed turbulent kinetic energy:

$$ k = \frac{1}{2}(\sigma_u^2 + \sigma_v^2 + \sigma_w^2)$$

#### Spatial and temporal correlations:

$$ R_{ij}(r, tau) = <u_i' (x,t)u_j'(x + r, t + \tau)>$$

The challenge is constructing a fluctuating field that approximates these statistical properties without explicitly resolving the turbulent flow beforehand. 


This is where Fourier synthesis comes in.

## What exactly is a Fourier mode ? 

A Fourier mode is a sinusoidal function that varies periodically in space and time. 

Consider a simple one-dimensional velocity fluctuation:

$$u'(x,t) = A cos(k_xx + \omega t + \Phi)$$

Here, 
- A is the fluctuation amplitude
- $k_x = 2\pi / \lambda$ is the spatial wavenumber
- $\lambda$ is the wavelength
- $\omega$ is the angular frequency
- $\Phi$ is the phase.

A single mode represents a spatially coherent oscillation, not a complete turbulent flow. 

Adding modes of different wavelengths creates an increasingly complex velocity signal. 

In turbulent flows, this is important because turbulence contains motions spanning a wide range of spatial scales. 

Large-scale motions are associated with low wave numbers, whereas small-scale motions are associated with high wave numbers. 

A Fourier synthesis method combines many such modes to approximate the desited turbulent velocity fluctuations. 

### Fourier representation

The turbulent velocity field is constructed as a superposition of randomly generated Fourier modes: $$u'_i(x,t) = \sum_{m=1}^{M} \sum_{n=1}^{N} [p_i^{m,n} cos(\theta_{m,n}) + q_i^{m,n} sin(\theta_{m,n})]$$
where the phase is $$\theta_{m,n} = \tilde{K}^{m,n} \cdot \tilde{x} \frac{\omega_{m,n}t}{x_0}$$
There are two summations, and understanding their difference is essential.

#### The first summation: m = 1, ..., M

This represents the discretization of the turbulence energy spectrum. 

Support the prescribed spectrum is $E(k)$. The continuous spectrum is divided into $M$ intervals: $$k_1, k_2, k_3$$

Each interval corresponds to a characteristic spatial scale. For example

- Small wavenumber k -- Large Wavelength $\lambda$ -- Large turbulent structures
- Intermediate k -- intermediate $\lambda$ -- Intermediate-scale motions
- Large k -- small $\lambda$ -- Small turbulent structures

The energy assigned to each interval is approximately $$ \Delta K_m = E(k_m) \Delta k_m$$
This, the target energy spectrum determines how much energy each group of Fourier modes receives. 

#### The second summation n = 1,....,N

For every spectral interval $m$ the authors generate $N$ random realizations of the corresponding Fourier mode. 

These realizations differ through their randomly generated coefficients and wavevectors. 

This is important because a single sinusoidal wave has a highly organized spatial structure. Multiple randomly oriented waves produce a more irregular field. 

The random modes collectively approximate the statistical behavior of turbulent fluctuations. 

## How are the amplitudes of the Fourier modes determined ? 

This is the central mathematical contribution of MDSRFG. 

For example, consider $$u'(t) = A cos(\omega t)$$
Its mean-square fluctuation is $$<u'^2> = \frac{A^2}{2}$$
Therefore, the amplitude determines the energy contained in that mode 

For multiple statistically decorrelated Fourier modes, the contributions to the mean-square fluctuation add: $$<u'^2> \approx \frac{1}{2} \sum_m A_m^2$$

The amplitude should consequently be proportional to the square root of the energy assigned to each spectral interval: $$A_m \prop \sqrt{E(k_m) \Delta k_m} $$
This explains why the spectral interval $\Delta k_m$ is so important.


Without it, refining the spectral discretization adds more modes without appropriately reducing their individual energy contributions. 

That is the problem the authors identify in the original DSRFG formulation. 


### The actual MDSRFG amplitude coefficients

Equations (42) and (43) give us: $$p_i^{m,n} = sign(r_i^{m,n}) \sqrt{\frac{4c_i}{N}E_i(k_m)\Delta k_m \frac{(r_i^{m,n})^2}{1 + (r_i^{m,n})}}$$
and $$ q_i^{m,n} = sign(r_i^{m,n}) \sqrt{\frac{4c_i}{N}E_i(k_m) \Delta k_m \frac{1}{1 + (r_i^{m,n})^2}} $$
Here $r_i^{m,n}$ is a standard normally distributed random variable, and $c_i$ is a normalization factor associated with the directional spectrum. 

The coefficient are designed so that the synthesized velocity variance approaches the prescribed value: $$ <u_i^2> \approx 2 c_i \sum_{m=1}^{M} E_i(k_m) \Delta k_m$$
This provides the mathematical connection between the prescribed turbulence spectrum and the synthetic velocity field. 

## What determines the spatial structure of the perturbations ?

The spatial structure is controlled by the wave vector $$ k^{m,n} = [k_x^{m,n}, k_y^{m,n}, k_z^{m,n}]$$
The wave vector determines both the wavelength and the direction in which the phases changes.

For example,  $$ cos(k_x x + k_y y + k_z z) $$

represents a three-dimensional oscillatory field whose constant-phase surfaces are perpendicular to $k$. The authors impose the conditions: $$k^{m,n} \cdot p^{m,n}  = 0$$
$$k^{m,n} \cdot q^{m,n}  = 0$$
and $$ abs(k^{m,n}) = k_m$$

These are Eqs. 20-22, inherited from the DSRFG construction. 

The orthogonality conditions are particularly important. 

For a Fourier mode $$ u' = p cos(k \cdot x) + q sin(k \cdot x)$$

Its divergence is $$\nabla \cdot u' = -(k \cdot p) sin(k \cdot x) + (k \cdot q) cos (k \cdot x) $$

Consequently, if $$k \cdot p = k \cdot q = 0$$
then we have $$\nabla \cdot u' = 0$$

for that Fourier mode, provided the amplitude and wave vector are spatially constant. 

This is a useful property for incompressible turbulence synthesis. However, spatially varying amplitudes and scale parameters in an homogensous field introduce additional terms, so the same argument does not guarantee an exactly divergence-free field everywhere. 

## What controls the temporal evolution ? 

The temporal dependence enters through $$\frac{\omega_{m,n}}{s_0}$$ where $s_0$ is the dimensionless temporal correlation parameter introduced by Castro and Pax. 

Increasing $s_0$ slows the temporal phase evolution of the modes, while decreasing it accelerates their evolution. 

The resulting temporal autocorrelation is given in Eq. 44: $$ R_{ii}(\tau) = \frac{2c_i}{N} \sum_{m=1}^{M} \sum_{n=1}^{N} E_i (k_m) \Delta k_m cos (\frac{\omega_{m,n}\tau}{s_0})$$
This equation shows that the temporal correlation is determined by the frequencies of the Fourier modes, their energy contributions, and the parameter $s_0$. 

Similarly Eq. 45 describes the spatial correlation: $$ R_{ii}(x, x') = \frac{2c_i}{N} \sum_{m=1}^{M} \sum_{n=1}^{N} E_i (k_m) \Delta k_m cos (\frac{k^{m,n}\cdot (x'-x)}{L_s})$$
Therefore, the two correlation parameters have distinct roles:

- $L_s$ adjusts the spatial correlation
- $s_0$ adjusts the temporal correlation

They do not directly specify individual eddy geometries. Rather, they modify the statistical correlation of the superposed field. 

## Main take away

A Fourier mode is not an individual turbulent eddy. 

Its a mathematical building block representing an oscillatory velocity field at a particular spatial scale and orientation. 

A turbulent eddy or coherent vortex structure can involve contributions from many Fourier modes. 

The purpose of Fourier synthesis is therefore not to prescribe the locations and shapes of individual vortices. It is to generate a velocity field whose collective fluctuations reproduce selected statistical properties of turbulence. 

That distinctions becomes particularly important in aircraft wakes, where coherent trailing vortices coexist with broadband turbulent fluctuations. 

For such a problem, the mean wake structure and coherent vortex dynamics would need to be represented appropriately by the underlying flow solution, while synthetic Fourier modes could supply the unresolved turbulent fluctuations at the LES inflow. 


# Reconstruction

Examine how Castro and Pax construct the Fourier modes in MDSRFG, starting from a prescribed turbulence spectrum and ending with a three-dimensional, time-dependent velocity perturbation field. 

There are three quantities we need to construct for every Fourier mode:
- The wave vector $k^{m,n}$, which determines its spatial scale and orientation. 
- The amplitude vectors $p^{m,n}$ and $q^{m,n}$, which determine its velocity fluctuations and energy. 
- The angular frequency $\omega_{m,n}$ which determines its temporal evolution. 

## Start with the turbulence statistics

The authors assume that the turbulence characteristics are known, either from experimental measurements or a preceding RANS simulations. 

For each velocity component, we need a target energy spectrum: $$ E_u(k), E_v(k), E_w(k)$$
The spectra describe how velocity variance is distributed across wavenumbers. 

For example, the authors use the following turbulence intensities and integral length scales in their first problem:

- Turbulence intensity -- streamwise u 8% -- Lateral v 16% -- Vertical w 24%
- Integral length scale -- streamwise u 0.6 m -- Lateral v 0.3 m -- Vertical w 0.1 m

These values describe an anisotropic turbulent flow because the fluctuation intensities and characteristic length scales differ between directions. 

These values describe an anisotropic turbulent flow because the fluctuation intensities and characteristic length scales differ between directions. 

The target velocity variances are $$ \sigma_i^2 = (I_i U_{avg})^2$$

The objective is to construct a fluctuating velocity field whose variances reproduce these target values. 

## Discretize the energy spectrum

The continuous wave number spectrum is divided into $M$ intervals. 

For the $m-th$ interval, we define $$k_m, \Delta k_m$$
The energy contribution associated with the interval is approximately $$\Delta K_m = E(k_m) \Delta k_m$$
The physical interpretation is straightforward: low wave number intervals contribute large-scale fluctuations, while high-wavenumber intervals contribute small-scale fluctuations. 

The authors use multiple random samples, $N$, within each spectral interval. Consequently, the total number of Fourier contributions is MN. 

Here, $M$ controls the resolution of the prescribed spectrum, whereas $N$ controls the number of random Fourier contributions used at each spectral interval. 

### Generate the amplitude vectors

For each pair $(m,n)$, the authors generate a standard normally distributed random variable: $$ r_i^{m,n} \sim \mathcal{N}(0,1)$$
The modified amplitude coefficients are given by $$p_i^{m,n} = sign(r_i^{m,n}) \sqrt{\frac{4c_i}{N}E_i(k_m)\Delta k_m \frac{(r_i^{m,n})^2}{1 + (r_i^{m,n})}}$$
and 

$$ q_i^{m,n} = sign(r_i^{m,n}) \sqrt{\frac{4c_i}{N}E_i(k_m) \Delta k_m \frac{1}{1 + (r_i^{m,n})^2}} $$

The normalized coefficients $c_i$ are determined from the target variance: $$\sigma_i^2 = 2c_i \int_{0}^{\infty}  E_i(k) dk$$
Notice an important property of the amplitude constructions:
 $$ (p_i^{m,n})^2 + (q_i^{m,n})^2 = \frac{4 c_i E_i(k_m)\Delta k_m}{N}$$

The random variable changes the relative contributions of the cosine and sine terms, but theur combined squared amplitude is fixed by the target spectral energy. 

This ensures that each Fourier contribution receives the appropriate share of the prescribed energy. 


## Construct the wavevectors

The wave vector associated with each Fourier contribution is $k^{m,n}$ with aforementioned constraints. These constraints ensure that the wavevector is perpendicular to both amplitude vectors. 

The wave vector controls the direction of phase variation, while the amplitude vectors control the directions of velocity fluctuation. 

For a constant-amplitude Fourier mode, these orthogonality constraints make the mode divergence-free. 

## Assign temporal frequencies

The original DSRFG formulation relates the frequency of the wavenumber and the mean flow velocity. 

Castro and Paz retain a random angular frequency $\omega_{m,n}$ and introduce a dimensionless temporal scaling parameter $s_0$.

The phase of each mode is $$ \theta_{m,n}(x,t) = \tilde{k}^{m,n} \cdot \tilde{x} + \frac{\omega_{m,n}t}{s_0}$$

The temporal frequency therefore controls how quickly the mode oscillates at a fixed spatial location. 

The parameter $s_0$ provides additional control over the temporal correlation without directly changing the prescribed amplitude coefficient.  

For instance, increasing $s_0$ stretches the temporal evolution of the synthetic fluctuations. 

This is important because two turbulent velocity fields can have the same kinetic energy spectrum but different temporal correlation characteristics. 

## Assemble the perturbation field

Once the wave vectors, amplitudes, and frequencies have been generated, the velocity perturbation at any spatial location and time is evaluated using $$u'(x,t) =\sum_{m=1}^{M} \sum_{n=1}^{N} [p_i^{m,n} cos (\theta_{m,n}) + q_i^{m,n}sin(\theta_{m,n})]$$

This calculation is repeated for the three velocity components. 

The result is $$U(x,t) = [u'(x,t), v'(x,t}, w'(x,t)]$$

The perturbations are then superimposed on the mean flow: $$u_{LES}(x,t) = \overline{U}(x) + u'(x,t)$$

A critical implementation detail is that the same realization of the Fourier modes must be evaluated consistently across spatial locations. Independently generating unrelated random fluctuations at every inlet node would destroy the intended spatial correlations. 









