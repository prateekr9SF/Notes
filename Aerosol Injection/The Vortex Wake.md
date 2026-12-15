
# Authors

McLean 2013

This section examines how the trailing vortex sheet develops into a pair of concentrated counter-rotating vortices and how these vortices subsequently evolve downstream. 


## Origin of the trailing vortex wake

As discussed in [[General Characteristics of the Velocity Field]], the spanwise velocity mismatch between the streams passive above and below the wing produces a vortex sheet at the trailing edge. 

McLean emphasizes that this is an inherent feature of three-dimensional lifting flow, even when the flow is modeled as inviscid. 

For idealized inviscid flow, the velocity magnitudes on either side of the sheet can be identical while their directions differ: $$ |V_{lower}| = |V_{upper}|$$.  It is this discontinuity in tangential velocity vector that constitutes the vortex sheet.  In real viscous flow, the wake is a shear layer of finite thickness containing small-scale turbulent motions. The infinitesimally thin vortex sheet is its mathematical idealization. 

### Bound and trailing vorticity

McLean describes the connection between the bound vorticity associated with the wing and the vorticity shed downstream. ![[Screenshot 2026-12-15 at 12.15.21 AM.png]]

Using the circulation notation of classical lifting-line theory, the sectional lift is $$ L'(y) = \rho_{\infty} U_{\infty} \Gamma(y)$$. The signed trailing vortex-sheet strength, under a conventional orientation, is $$\gamma_t(y) = -\frac{d \Gamma}{d y} $$. Consequently, the trailing vorticity distribution depends on the spanwise gradient of circulation, rather than simply the  local magnitude of circulation. 

![[Screenshot 2026-12-15 at 12.18.09 AM.png]]

For a typical wing:

- Bound circulation is generally large inboard and decreases toward the tip. 
- Trailing vorticity is relatively wea inboard and strongly concentrated near the tip. 
- Nevertheless, the entire span contributes vorticity to the mature wake.

McLean establishes that the next signed vorticity flux through a plane enclosing the entire trailing wake is zero: $$ \int_{S_{wake}} \omega_x dS = 0 $$. For a symmetric spanload, the magnitudes of the vorticity fluxes shed from each half of the wing equal the bound vorticity flux at the centerline: $$ |\Gamma_{left} = |\Gamma_{right}| = |\Gamma(0)|$$
The signs are opposite because the two vortices are counter-rotating. 

## Vortex-sheet roll up

Within the first couple of wingspan downstream, the trailing vortex sheet of a typical clean wing rolls up towards its outer edges, forming two distinct vortex cores.

### Why does does the sheet roll up ? 

McLean makes a particularly interesting distinction here. Roll-up is not necessarily the result of an instability or viscous effects. The mechanisms discussed here are: 

- Nonuniform downwash deforms the trailing vortex sheet. 
- The high concentration of trailing vorticity near the tips promotes roll-up. 
- Even an elliptically loaded wing cannot generally sustain an undistorted vortex sheet. 

McLean cites Spalart, who explains roll-up through the kinematics of the vortex sheet and the edge singularity associated with idealized tip loading. Real wings do not exhibit a literal singularity, but their concentrated tip region vorticity still produces roll-up. 

## Entrainment during roll up

Another important observation is that initially nonvortical ambient air becomes incorporated between the coils of the rolling vortex sheet. 

Thus, the mature vortex core contains more than just the fluid originally passing through the wing boundary layers. This entrainment is one of the mechanisms particularly relevant to aircraft plume mixing. 


# Internal structure of the rolled up vortex cores

During roll-ip, the vortex lines are swept outward toward the edges of the sheet and develop a helical configuration. 

McLean distinguishes between two situations:

Inviscid idealization:
- Tightly wound spiral sheets
- Continued stretching and winding
- Concentrated vorticity within sheets
- Helical vortex lines

Real viscous flow
- Diffuse vortex cores
- Merging of adjacent coils through turbulent diffusion
- Continuous vorticity distribution
- Helical vortex lines closely aligned with streamlines

![[Screenshot 2026-12-15 at 12.39.17 AM.png]]


### Vorticity distribution within the core

Because the original vortex sheet contains stronger vorticity near the wingtip, the rolled-up vortex exhibits:

- A central region of intense vorticity. 
- An extensive outer region containing weaker, distributed vorticity. 

McLean makes an important quantitative observation: 

- Approximately 30% of the total core vorticity flux is contained within the intense central region identified by $r_1$. The remaining 70% is distributed outside this region. 

This percentage pertains to the particular vortex distribution discussed by McLean, rather than being a universal constant. 

It also explains why representing the entire wake using two highly concentrated line vortices can obscure important features of the actual flow field. 

### Vortex-pair descent and the descending oval

Following roll-up, the counter-rotating vortex cores descend relative to the aircraft flight path. 

McLean prefers to interpret this descent as convection by the persistent downwash field rather than than attributing physical causality to mutual vortex induction. 

As the vortices descend, they carry a surrounding region of fluid with them. McLean refers to this region as the descending oval. 

![[Screenshot 2026-12-15 at 1.01.48 AM.png]]

### Classical estimate of descent velocity

For two idealized counter rotating line vortices of equal circulation magnitude $\Gamma$ , separated by a distance $b_0$, the descent velocity is $$w_d = \frac{\Gamma}{2 \pi b_0}$$. For an elliptically loaded wing, $$\Gamma_0 = \frac{4L}{\pi \rho_{\infty}U_{\infty}b}$$ and the effective vortex separation is approximately $$ b_0 = \frac{\pi b}{4}$$
Combining these expressions gives us: $$w_d = \frac{8L}{\pi^3 \rho_{infty}U_{\infty}b^2} $$

This provides the following scaling: $$ w_d \propto \frac{L}{\rho_{\infty}U_{\infty}b^2}$$
These are supplementary classical vortex-pair relations, included to quantify McLean's qualitative discussion. 

They indicate that all else being equal, heavier aircraft and aircraft operating at lower atmospheric densities generate faster-descending vortex pairs. 

### Velocity, vorticity and pressure distributions

McLean presents three normalized distributions along a horizontal line passing through the centers of the vortex cores. 

- Spanwise coordinate: $y/b_0$
- Vertical velocity: $wb_0 \Gamma$
- Vorticity: $w b_0^2 \Gamma$
- Pressure disturbance: $\Delta p b_0^2 /(\rho \Gamma^2)$

### Circumferential velocity

![[Screenshot 2026-12-15 at 1.20.49 AM.png]]




## Vorticity

![[Screenshot 2026-12-15 at 1.21.18 AM.png]]

For an axisymmetric vortex, $$\omega_x = \frac{1}{r} \frac{d(rv_{\theta})}{dr}$$. The idealized Rankine vortex consequently has constant vorticity distributions, as demonstrated in McLean's fig. 8.1.8b. 


### Pressure disturbance

![[Screenshot 2026-12-15 at 1.24.44 AM.png]]

The radial pressure gradient balances the centripetal acceleration: $$ \frac{dp}{dr} = \rho \frac{v_{\theta}^2}{r}$$. Consequently, the pressure decreases toward the vortex center. 

McLean observes that the strongest pressure deficits are concentrated within the intense central core. The associated low temperature can cause water-vapor condensation, making the vortex visible. 

However, the visible condensation does not necessarily represent the full spatial extent of the vortex core. 

## Axial velocity within the vortex core

The vortex core does not simply exhibit rotational motion. McLean also identifies a streamwise velocity excess within the core, which he describes as an axial jet. ![[Screenshot 2026-12-15 at 1.31.35 AM.png]]

The local velocity field therefore contains both axial and circumferential components: $$u = u_x e_x + v_{\theta}e_{\theta}$$
under the approximation of negligible radial velocity. 

This is consistent with the helical streamline configuration discussed earlier. McLean returns to the physical explaination of this axialjet in Section 8.1.4. 

# Vortex decay and collapse

McLean distinguishes gradual vortex decay from large-scale vortex breakup. 

## Viscous and turbulent decay

Molecular viscosity gradually diffuses vorticity. Small-scale turbulence also contributes to this diffusion, although turbulent transport is suppressed by the curvature of the rotating flow. 

Consequenlty, the vortex cores can remain coherent over considerable distances. 

McLean estimates that, for a large aircraft, vortices could persist for hundreds of miles if molecular viscosity and small-scale turbulent diffusion were the only dissipation mechanisms. 

## Large-scale instability

In reality, large-scale instabilities distort and eventually break-up the vortex pair.  Once of the principal mechanism discussed is the Crow instability by Crow 1970. 
![[Screenshot 2026-12-15 at 1.39.10 AM.png]]

The instability develops through long-wavelength distortions of the vortex pair. As the disturbances grow, portions of the two vortices approach each other, ultimately producing vortex loops and more complex turbulent structures. 

McLean gives a typical persistence distance on the order of 10 miles for large-aircraft vortices, substantially shorter than the distance expected from small-scale diffusion alone. This is an illustrative scale, not a universal wake lifetime. 

More on the turbulent nature of the slender wake is discussed in [[The Real Flowfield Far Downstream of the Airplane]]
