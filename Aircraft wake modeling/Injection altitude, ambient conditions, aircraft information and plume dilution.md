The present study focuses on the aircraft injection of $H_2SO_4$ at an altitude of 20 km which has been simulated by many global model studies. Typical ambient conditions corresponding to this altitude in the tropics are assumed: pressure = 55 mb, T = 217 K, RH = 0.6\%, and ionization rate = 12.5 ion-pairs $cm^{-3}$ $s^{-1}$. 

The background (relative to freshly injected plume) aerosol is assumed to have a log-normal size distribution with a median diameters of 500 nm and a geometric standard deviation of 1.6 and the total surface area of ambient backgroud aerosol is assumed to be 10 $\mu m^2/ cm^3$, corresponding to a potential stratosphere with an enhanced stratospheric aerosol layer due to ongong SAI. 

In this study of detailed aerosol microphysics in the aircraft plume with $H_2SO_4$ injection, we use the characterization of the DLR ATTAS research aircraft used in a previous field campaign: fuel flow rate  = 0.164 kg $s^-1$, true air speed  = 163 m$s^-1$, exit exhaust temperature = 624 K, and jet fuel combustion water emission index  = 1.225 Kg water kg fuel $^-1$, fuel sulfir content  = 500 ppm with $S-to-H_2SO_4$ conversion efficiency of 2$\%$, and exit chemiion (positive +negative) concentration  = $2 \times 10^9/ cm^3$.

The soot particles generated during engine combustion are assumed to have a log-normal size distribution with a median diamters of 45 $nm$, a geometric standard deviation of 1.6, and an emission index of $10^{15}$ kg/fuel, which are based on ground-based characterization of soot particle emissions from the DLR ATTAS research aircraft. 

For the $H_2SO_4$ injection cheme, it is expected that $H_2SO_4$ will come from liquid sulfuric acid atmoized into droplets and then evaporated shortly after injection (into the exhaust manifold). 


In such a case, residual particles may exist as a result of impurity (not evaporable into the conditions) of liquid sulfuric acid and/or incomplete evaporation of atomized droplets. 

To account for such a potential effect, we consider another mode of particles (named impurity particles) in the initial particles in the exhaust. The concentrations and size distributions of impurity particles can be calculated from the impurity fraction, sulfur injection rate (SIR), and size distributions of atomized droplets. 

Due to the lack of information available, the atmozied droplets are assumed to have a number median diameter of $10 \mu m$ and a geometric standard deviation of 1.6 in the present study. $f_{impurity}$ is assumed to be 0.1$\%$ for the baseline case, but a sentivity study is carried out. 


## Dilution Model

The dilution or mixing of the aircraft plume is a key process that determines the conditions under which particles (including contrails) form, evolve, and interact. Schumann et al. analyzed exhaust dilution from measurements in more than 0 plume encounters in the upper troposphere and lower stratosphere for plume ages of milliseconds to 95 min and dound that the bulk dilution ratio (DR) measured in these encounters under a wide range of conditions can be approximtated by $$ DR = 7000 (t/t_0)^{0.8}, t_0 =1 s, 0.006 s < t < 10^5 s$$
where $t$ is the plume age (in s) and DR is defined as the ratio of the mass of plume gases to the mass of fuel burned per unit flight distance ($m_{fuel}$, kg fuel km^{-1}) from which the plume cross-sectional area $A$ can be calculated as $$ A = DR m_{fuel}/\rho$$
where $\rho$ is the air density within the exhaust plume. 

In this study, our plume simulation starts at $t = 0.003 s$ and we use the $DR$ equation above to calculate $DR$ for $t < 10^4$ seconds. For $t \ge 10^4$ seconds, we use the following equation to parameterize the dispersion of the plume in the stratosphere: $$DR = DR_1 (t/t_1)^{\gamma}$$
where $t_1 = 10^4$ seconds and $t \geq 10^4$ seconds.  Here $DR_1$ is the dilution ratio at $t = t_1$ from the $DR$ equation above and $\gamma$ is the dilution exponent coefficient that depends on atmospheric stability and wind shear $\gamma = 1.5$ is used in this study. 

it should be noted that our simplified silution parameterization assumes uniform mixing across the plume corss-section, representing average conditions within the exhaust plume. 

With a. given SIR, $H_2SO_4$ vapor concentration at the engine exit is calculated as:

$$C_{H_2SO_4} = SIR N_A \rho / (M_s m_{fuel}DR_0)$$
where $N_A$ is the Avogrado's number and $M_S$ is the molecular weight of sulfur. $DR_0$ is the bulk dilution ratio at the engine's exit point. 


