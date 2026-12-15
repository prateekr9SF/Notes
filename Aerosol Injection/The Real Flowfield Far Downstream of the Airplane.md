# Authors
McLean 2013

This section picks up where [[The Vortex Wake]] left off. 

While the earlier section [[The Vortex Wake]] describes the formation, roll-up and break-up of the trailing vortex wake, this section examines what happens to the flowfield during and after wake collapse. 

McLean is particularly interested in how the following quantities evolve as the wake loses its coherent structure:

- Vorticity
- Momentum
- Velocity disturbances
- Spatial extent of the disturbed atmosphere

This discussion assumes an aircraft that has been in steady level flight at high altitude for a sufficiently long time. The complexities associated with takeoff, climb and the starting vortex are excluded. 


## Transition from coherent vortices to a turbulent wake 

For a considerable distance downstream, the rolled wake retains its relatively compact descending-oval structure. During this phases, the velocity and vorticity distributions change relatively slowly. 

Eventually, large-scale instabilities, such as the Crow instability, develop and cause the coherent vortices to break up into loops and eddies. 

![[Screenshot 2026-12-15 at 12.16.00 PM.png]]

Following breakup, the turbulent flow contains motion across a wide range of length scales and occupies a substantially larger region than the original descending oval. 

However, McLean emphasizes that vortex breakup does not imply the instantaneous disappearance of vorticity. 

## Instantaneous versus time-averaged wake

The instantaneous flow following wake collapse is highly chaotic. Nevertheless, the time-averaged flow must retain an underlying structure consistent with the upstream vortex system. 

McLean proposes Reynolds averaging in the aircraft reference frame: $$ u(x,t) = \overline{u}(x) + u'(x,t)$$
Similarly,  $$ \omega(x,t) = \overline{\omega}(x) + \omega'(x,t)$$. The mean vorticity is $$ \overline{\omega} = \nabla \times \overline{u}$$ and must satisfy $$ \nabla \cdot \overline{\omega} = 0$$. Therefore, mean vortex lines cannot terminate within the fluid domain, just as instantaneous vortex lines cannot. 

The mean flow must also satisfy the Reynolds-averaged Navier-Stokes equations, with Reynolds stresses accounting for momentum transport associated with both turbulence and large-scale instability motions. 

## The slender-wake approximation

Although vortex breakup produces substantial changes in the wake, the mean flow evolves over a streamwise distance that is large compared with its cross-sectional dimensions. 

McLean therefore considers the far wake to be effectively slender. 

If $L_x$ and $L_\perp$ represent characteristic streamwise and transverse length scales: $$ L_x >> L_{\perp}$$ and, in a characteristic scaling sense, $$\frac{\partial}{\partial x} << \frac{\partial}{\partial y}, \frac{\partial}{\partial z} $$
Consequently, the evolution of the flow in successive cross-stream planes resembles the temporal evolution of a two-dimensional unsteady flow. 

The corresponding approximate transformation is $$t_{wake} \approx \frac{x}{U_{\infty}} $$
$$\frac{\partial}{\partial t_{wake}} \approx U_{\infty} \frac{\partial}{\partial x}$$. This motivates McLean's use of two-dimensional vortex diffusion examples to explain the three-dimensional far wake. 

## Diffusion of a single isolated vortex

McLean fist considers an axisymmetric vortex in an infinite two-dimensional domain. Initially, the vorticity is concentrated within a relatively small core. With time, diffusion spreads the vorticity over a progressively larger region. 

Although peak vorticity decreases, the integrated vorticity remains constant: $$\Gamma = \int_A \omega_x dA = constant$$. For an axisymmetric vortex, $$\Gamma = 2 \pi \int_{0}^{\infty} \omega_x(r) r dr $$. Therefore, diffusion alone can reduce the local vorticity magnitude without reducing the total circulation of an isolated vortex in a unbounded domain. 

This distinction is essential: a weaker vortex core does not necessarily imply a reduction in total circulation. 

## Diffusion of two counter-rotating vortices

The situation changes when two vortices of opposite circulation are present. Initially, $$\Gamma_L = + \Gamma_0$$ and $$\Gamma_R = - \Gamma_0$$. The total signed circulation is zero: $$\Gamma_R + \Gamma_L = 0 $$.As diffusion proceeds, the vorticity distribution expand toward the symmetry plane. Eventually, the regions of positive and negative vorticity interact. 

Unlike the isolated-vortex example, diffusion now reduces the magnitude of circulation within each half of the domain: $$|\Gamma_L(t)| \rightarrow 0 $$ and  $$|\Gamma_R(t)| \rightarrow 0 $$. McLean describes this as vorticity annihilation through interaction with vorticity of the opposite sign at the symmetry plane. 

## Vortex reconnection in three-dimensional flow

In the three-dimensional mean flow, vortex lines cannot simply terminate downstream. Therefore, as the streamwise vorticity flux decreases, some vortex lines must turn toward the symmetry plane and reconnect with vortex lines originating from the opposite half of the wing. 

Since these vortex lines are already connected upstream through the bound vorticity, the downstream reconnection produces closed vortex loops. 

![[Screenshot 2026-12-15 at 12.54.16 PM.png]]

The resulting wake structure has three important characteristics:

- The vortex cores spread both inward and outward. 
- Vortex lines reconnect progressively across the symmetry plane
- The circulation associated with each half of the wake decreases downstream

The reconnection process is distributed over a long downstream distance rather than occurring at a single location. 

## Physical mechanism governing reconnection

McLean then attempts to explain the reconnection mechanism using velocity gradients at the aircraft symmetry plane. 

For a Cartesian velocity field: $$u = (u,v,w)$$, the vorticity components are $$ \omega_x = \frac{\partial w}{\partial y} - \frac{\partial v}{\partial z}$$ $$\omega_y = \frac{\partial u}{\partial z} - \frac{\partial w}{\partial x}$$ $$\omega_z = \frac{\partial v}{\partial x}  - \frac{\partial u}{\partial y}$$
For vortex lines to reconnect across the symmetry plane, a nonzero spanwise vorticity component $\omega_y$ must develop there. 

Using McLean's coordinate convention, the reconnecting vorticity must have the opposite sign to the bound vorticity on the wing: $$\omega_{y,bound} > 0$$ $$\omega_{y,reconnection} < 0$$. Once mechanism for producing this negative vorticity is the progressive reduction of downwash.

Since downwash corresponds to negative vertical velocity $$ w < 0$$, a reduction in downwash magnitude means that $w$ approaches zero downstream: $$\frac{\partial w}{\partial x} > 0 $$. Consequently $$-\frac{\partial w}{\partial x} < 0$$. This contributes to the negative spanwise vorticity required for reconnection. 

McLean argues that because the streamwise velocity gradients are relatively small, the reconnecting vorticity is weak and distributed over a large distance. 

## Formation of the vertical curtain

This is one of the most interesting concepts in this section, particularly from the perspective of aerosol transport. 

As the vortex wake evolves, some vorticity diffuses beyond the boundary of the descending oval. This fluid is transported upward relative to the descending oval, forming a vertical structure that McLean calls a curtain. 

![[Screenshot 2026-12-15 at 1.16.02 PM.png]]

###  Importance of the reference frame

The curtain does not necessarily move upward relative to the surrounding atmosphere. Let: 

- $W_o$ denote the vertical velocity of the descending oval.
- $W_c$ denote the vertical velocity of the curtain fluid. 

Taking positive vertical velocity as upward, McLean's description corresponds to $$ W_o < W_c < 0$$

In the reference frame of the descending oval, $$W_{relative} = W_c - W_o > 0$$
For example, suppose $$W_o = -2.0 m/s$$ and $$W_c = -0.5 m/s$$. The curtain then appears to move upward at 1.5 $m/s$ relative to the oval, even though it is descending relative to the atmosphere. 

McLean bases this proposed structure on two-dimensional unsteady calculations of laminar vortices in a stratified atmosphere by Spalart 1996. He assumes that a qualitatively similar structure develops in the turbulent mean flow during wake break up.

This is a physically motivated hypothesis rather than a demonstrated universal feature of every aircraft wake. 

## Evolution of the overall wake geometry

As the wake progresses downstream, three processes occur simultaneously: 

- The descending oval spreads and becomes more diffuse.
- Circulation decreases through reconnection
- The descent velocity decreases while the vertical curtain grows taller. 

![[Screenshot 2026-12-15 at 1.26.46 PM.png]]

The resulting time-averaged vortex system consists of closed loops that include the bound vorticity, trailing vorticity and a long, diffuse downstream reconnection region. 

McLean notes that the downstream reconnection region is topologically similar to a starting vortex, but is spread over a much larger area, particularly in the streamwise direction. 

## Limitations of our current steady RANS framework

- Vortex-sheet formation $\rightarrow$ RANS can capture
- Vortex-sheet roll-up $\rightarrow$ RANS can capture, resolution dependent
- Coherent vortex descent $\rightarrow$ RANS can capture
- Mean vortex diffusion $\rightarrow$ Turbulence-model dependent
- Crow instability growth $\rightarrow$ Not explicitly resolved
- Time-dependent vortex reconnection $\rightarrow$ Not explicitly resolved
- Post-collapse turbulent dispersion $\rightarrow$ Requires appropriate modeling
- Vertical curtain formation $\rightarrow$ Not guaranteed

Refer to [[RANS LES solution for farfield wake physics]]

