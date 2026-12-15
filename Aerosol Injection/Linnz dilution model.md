![[Wind Shear Plume Evolution.png]]This is described in section 2.2.2: A new derivation for plume evolution over long times

It is a physically derived coefficient rather than an empirically fitted parameter. The derivation considers the combined effects of atmospheric vertical wind shear and vertical turbulent diffusion on plume dilution. 

# Initial plume geometry

The authors assume that the initial plume is a rectangular prism with dimensions:

- $L_x$: Horizontal plume dimension parallel to the shear. 
- $L_y$: Horizontal plume dimension perpendicular to the shear. 
- $H$: Vertical plume extent. 

The initial plume volume is $$V_0 = L_x L_y H$$
The vertical wind shear is defined as $$S=\frac{\partial U}{\partial z}$$![[Screenshot 2026-12-14 at 4.07.48 PM.png]]

Shear stretches the plume and increases the surface area across which vertical diffusion can occur. Shear alone however, does not cause dilution. 

### Shear-induced surface area

The relative horizontal velocity between the top and bottom of the plume is $$ \Delta U = SH$$
After time $t$, the relative horizontal displacement becomes $$ \Delta x = SH t.
$$
The horizontal projection of the additional surface area exposed to the vertical diffusion is therefore $$A = SHtL_y$$
## Vertical diffusion

The characteristic vertical diffusion length is approximated as $$ \delta \sim \sqrt{K_zt}$$
where $K_z$ is the vertical turbulent diffusivity. The concentration gradient across the diffusive layer is approximated as: $$\frac{\partial C}{\partial z} \sim \frac{C(t)}{\sqrt{K_z t}}$$.  Using Fick's law, the total outward diffusive flux through the two sides of the plume becomes $$F \sim 2K_z \frac{C(t)}{\delta}A$$. Substituting the expressions for $A$ and $\delta$, $$Fv\sim 2K_z \frac{C(t)}{\sqrt{K_z t}}SHtL_y $$.  Simplifying gives us: $$ F \sim 2C(t) SHL_y \sqrt{K_zt}$$. This corresponds to Eq.2 in the paper. 

## Temporal evolution of concentration

The rate of reduction in plume concentration is obtained by dividing the outward diffusive flux by the prism volume: $$\frac{dC}{dt} = - \frac{F}{V_0} $$
Substituting for outward diffusive flux F: $$\frac{dC}{dt} = - \frac{2C(t) SH L_y \sqrt{K_z t}}{H L_x L_y}$$
Upon further simplification: $$\frac{dC}{dt} = -\frac{2S \sqrt{K_z}}{L_x} C(t)t^{1/2}$$. This corresponds to Eq.3 in the paper. 

Integrating the above equation over a time interval gives us $$C(t) = C_0 exp \bigg[-\frac{4S \sqrt{K_z}}{3L_x} t^{3/2} \bigg] $$

# Derivation of the dilution coefficient

The authors define dilution as $$D(t) \equiv \frac{V(t)}{V_0} = \frac{C_0}{C(t)}$$

Consequently, we have $$ D(t) = exp \bigg [\frac{4S \sqrt{K_z}}{3L_x} t^{3/2} \bigg] $$

Comparing this with $$D(t) = exp(kt^{3/2})$$, we obtain $$ k = \frac{4S \sqrt{K_z}}{3L_x}$$
The units of $k$ are $s^{-3/2}$, ensuring that the exponent is dimensionless. 


# Values considered in the paper

The authors assume a constant vertical wind shear of $$S = 0.002 s^{-1}$$
Using the parameters specified in the paper, the following diffusion coefficients can be calculated:

- Scenario: Low diffusivity: $K_z$ 0.001 $L_x$:30 km $k: 2.811 \times 10^{-9}$
- Scenario: Medium diffusivity: $K_z$ 0.01 $L_x$:30 km $k: 8.889 \times 10^{-9}$
- Scenario: High diffusivity: $K_z$ 0.1 $L_x$:30 km $k: 2.811 \times 10^{-8}$
- Scenario: Turbulent burst: $K_z$ 10 $L_x$:30 km $k: 2.811 \times 10^{-7}$


![[Wind Shear Plume Evolution 1.png|489]]

One of the most interesting implications is that aircraft heading relative to atmospheric shear becomes an injection design parameter. 

An aircraft injecting $SO_2$ perpendicular to the shear direction produces a smaller $L_x$, resulting in a faster dilution than an aircraft injecting parallel to the shear direction. 

However, the authors acknowledge that this derivation is a simplified geometric approximation. Its validity depends on the diffusive layer remaining sufficiently small relative to the plume volume. it does not explicitly resolve three-dimensional turbulence, vortex dynamics or spatial concentration variations. 

The cancelation of H and $L_y$ is therefore a consequence of the modeling assumptions, rather than a general physical result applicable to all aircraft plumes. 