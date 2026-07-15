The Kolmogorov scales provide an estimate of the length, velocity and time scales for the smallest eddies in a turbulent flow. 

The integral length scale is a characteristic size of the energy-bearing eddies. 

Another important measure of any turbulent flow is how intense the turbulent fluctuations are. We quantify this in terms of the specific normal Reynolds stress components: $\overline{u^{'2}}, \overline{v^{'2}}, \overline{w^{'2}}$.

These three normal Reynolds stresses can also be regarded as the kinetic energy per unit mass of the fluctuating velocity field in the three coordinate directions. 
These Reynolds stresses are often normalized relative to the freestream mean-flow velocity, $U_e$, according to: $$\tilde{u} = \frac{\sqrt{u^{'2}}}{U_e}$$, $$\tilde{v} = \frac{\sqrt{v^{'2}}}{U_e}$$, $$\tilde{w} = \frac{\sqrt{w^{'2}}}{U_e}$$
where $\tilde{u}$, $\tilde{v}$ and $\tilde{w}$ are known as relative intensities in the $x,y$ and $z$ directions, repectively. 

These three intensities have different values throughout as the turbulence is anisotropic in nature, i.e, the normal-stress components are unequal. 

If we sum the three normal Reynolds stresses and multiply by 1/2, we have the turbulent kinetic energy, which we denote by the symbol $k$: $$ k \equiv \frac{1}{2} (\overline{u^{'2}} + \overline{v^{'2}} + \overline{w^{'2}})$$

Many turbulence models in current use cannot distinguish the individual normal Reynolds stresses. Rather, only $k$ is provided from the turbulence model. When this is true, we often specify relative turbulence intensity by assuming fluctuations are more-or-less isotropic:

$$\overline{u^{'2}} \sim \overline{v^{'2}} \sim \overline{w^{'2}}$$

We then define $$ T \equiv 100 \sqrt{\frac{2}{3} \frac{k}{U_e^2}}$$
which gives the relative intensity in percent. 
