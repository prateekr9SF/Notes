Lock-in in transonic buffet is the synchronization of buffet-induced flow oscillations with  a structural mode, leading to a coupled aeroelastic instability characterized by large-amplitude limit cycle oscillations. 

In simple terms, buffet is a fluid oscillator and wing structure is the structural oscillator. 

In Lock-in, both oscillators phase-lock and behave as one system. 


## Frequency proximity: Enabling interaction in the first place. 


Frequency proximite is the entry condition for lock-in. The buffet mode has its own natural frequency set by shock-boundary layer dynamics, while the structure has its natural frequency governed by stifness and mass. If these two frequencies are far apart, the interaction is weak and largely linear: The structure simply responds to the buffet forcing without altering it. 

However, as the two frequencies approach each other, nonlinear coupling terms become effective, allowing the flow and structure to influence each other's dynamics. 

From a dynamical systems perspective, this is analogous to the capture of syncronization: the closer the frequencies, the easier it is for the system to pull them together into  a common oscillation. 

In transonic buffet, this proximity allows the structrual motion to modulate the shock position and separation bubble, which in turn modifies the unsteady aerodynamic forcing. 

Without this proximity, the system never eneters the regime where feedback can build up. So frequency proximity does not cause lock-in by itself but it is a necessary condition for any meaningful coupling to occur. 

## Sufficient energy transfer: Sustaining the oscillation

Even if the frequencies are close, lock-in will not occur unless there is net energy transfer from the flow to the structure. This is the condition that determines whether the coupled motion will grown, decay or stabilitze into a limit cycle. 

In transonic buffet, the unsteady pressure field associated with the oscillating shock can do work on the structure. For lock-in, this work must be positive on average over a cycle, meaning the flow is effectively feeding energy into the structrual motion. 

This is where the problem becomes fundamentally aeroelastic. The structrual motion modifies the flow, and the flow responds with pressure fluctuations that either reinforce or damp the motion. If the reinforcement dominates, the system behaves like a self-excited oscillator, similar to flutter and  alimit cycle oscillation emerges. 

If the energy transfer is insufficient (due to high structrual damping or weak shock unsteadiness), the oscillation cannot be sustained, and lock-in does not occue or exists only in a very narrow range.  

In this sense, sufficient energy transfer is what turns coupling into instability. 


## Favorable phase relationship: controlling the direction of energy flow

The phase relationship between aerodynamic forcing and structural motion is what determines whether energy is added to or removed from the system. For sustained lock-in the unsteady aerodynamic forces must be properly phased with the structrual velocity, not just the displacement. 

Specifically, the aerodynamic moment (or force) should be such that it does positive work over a cycle, which typically requires it to be approximately in phase with velocity (or slightly leading displacement). 

If the phase is unfavorable, say, the aerodynamic force lags in a way that opposes motion, then the flow extracts energy from the structure, and the oscillation is damped. 

What makes transonic buffet particulalry interesting is that the shock dynamics introduce a nonlinear phase lag that depends on mach number, angle of attack, and separation characteristics. 

As these paramters change, the phase between shock motion and strictrual motion shifts, which can ambruptly switch the system from energy-damping to energy feeding behavior. 

This is why lock-in often appears suddenly over a narrow paramter range: the system crosses a threshold where the phase alignment becomes constructive, enabling sustained energy transfer. In that sense, phase is the control knob that determines the sign of the aeroelastic feedback loop. 

## Two DOF airfoil in transonic flow

In the context of 2DOF airfoil (plunge H and pitch $\alpha$) in transonic flow, lock-in can be understood as the nonlinear syncornization between a flow oscillator (buffet) and a structrual oscillator (airfoil modes). 

The structural dynamics are governed by. 

where $L(t)$ and $M(t)$ are the unsteady aerodynamic lift and moment. Unlike classical fluter problems, in transonic buffet loads are not purely motion-induced; instead they contain an intrinsic buffet forcing component associated with shock oscillation, associated with shock oscillation, so that $L(t)$, $M(t) include contributions of the form $\sim A_b cos(\omega_bt)$, where $\omega_b$ is the natural buffet frequency.

The system therefore consists of a solf-excited flow mode interacting with a structrual system, rathern that  apassive structure responding to linear aerodynamics. 

The first requirememtn for lick-in is frequency proximity between the buffet mode and one of the structral modes. The 2DOF airfoil has two natural frequencies: typically  apluge-dominated mode and a pitch-dominated mode and lock-in occurs when $\omega_b \approx \omega_s$ for one of these. 

In transonic flows, the coupling is usually stronger with the pitch modem since shock motion generates large moment fluctuations. When this proximite conditio is satisfiedm the buffet oscillation and structrual motion can no longer evolve independently; instead, nonlinear coupling allows the system to adjust its frequency and collapse to a single syncronized value $\omega \approx \omega_s$.

In this regime, the observed frequency in lift, moment, and motion signals become identical, which is  a clear signature of lock-in. 

However, frequency proximity alone is not sufficient: the system must also sustain motion through net positive energy transfer from the flow to the structure. The total structural energy of the 2DOF system is $$E = \frac{1}{2}m \dot{h}^2 + \frac{1}{2}I_{\alpha}^2 + \frac{1}{2}k_hh^2 + \frac{1}{2}k_{\alpha}^2$$
and its rate of change is $$ \frac{dE}{dt} = L\dot{h} + M\dot{\alpha} - c_h\dot{h}^2 -c_{\alpha} \dot{\alpha}^2$$
Over one oscillation cycle, the aerodynamic work input is $$W = \int_{0}^T \bigg( L \dot{h} + M\dot{\alpha}\bigg)dt$$
and lock-in requires that this work exceed the energy dissipated by structural damping. 

In practive, the pitch contribution $M \dot \alpha$ dominates in transonic buffet, because the oscillating shock produces strong moment fluctuation. Physically, this creates a feedback loop; shock motion generates an unsteady moment, the moment drives pitch motion, and the pitch modifies the shock position and separation, reinforcing the original distrubance. 

When this loop produces net positive work, the oscillation grown and stabilizes into a limit cycle. 

The direction and magnitude of this energy transfer are determined by the phase relationship between aerodynamic forcing and structural motion. If we represent the pitch motion as $\alpha(t) = A_{\alpha}cos (\omega t)$ and the aerodynamic moment as $M(t) = A_M cos(\omega t + \phi_M)$, then the work done over a cycle scales as: $$W_{\alpha} \propto \int_{0}^{T} M(t) \dot{\alpha}(t) dt \propto sin(\phi_M) $$
This shows that energy transfer depends entirely on the phase angle $\phi_M$: If $sin (\phi_M) > 0$, the aerodynamic moment does positive work and feeds energy into the structure. If $sin(\phi_M) < 0$, it damps the motion. 

For lock-in, the phase  must lie in the range $0 < \phi_M < \pi$, correponding to a situation where the aerodynamic moment is effectively in phase with the pitch rate. 

In transonic flow, this favorable phase arises from shock lag, separation dynamics, and convective delayes, which introduce a nonlinear phase shift between motion and focring. Small changes in flow conditions can shift this phase significantly, explaining why lock-in  often appears abrubply. 

## Elastic modulus E: stiffness and frequency placement

The elastic modulus primarily controls the structraul stiffness, and therefore the natural frequencies: $$ \omega_h \sim  (\frac{k_h}{m})^{0.5}$$ and $$ \omega_{\alpha} (\frac{k_{\alpha}}{I_{\alpha}})^{0.5} $$
with $k_h$, $k_{\alpha} \propto E$. 

Increasing E raises both plunge and pitch frequencies. This directly effects frquency proximity: if the buffet frequency $\omega_b$ is ficed my the flow, changing $E$ shifts the structure relative to it. A stiffer structure (higher E) can move the system out of the lock-in band, while a more flixible structure can bring a structureal mode closer to $\omega_b$, making syncronization more likely. 

beyond frequency, stiffness also affects energy transfer. A more compliant structure allows larger motion amplitudes for the same aerodynamic forcing, which can enhance the work term: $$ W = \int (L \dot{h} + M \dot{\alpha}) dt$$
This tends to strengthen the aeroelastic feedback loop, making lock-in more robust and widening the lock-in region. 

Conversely, a very stiff structure resists motion, reducing aerodynaic work input and making lock-in harder to sustain. 

## Center of gravity location: inertial and mode coupling

The CG location is extremely important because it controls the intertial coupling between plunge and pitch. In the 2DOF equations: $$ m\ddot{h} + S_{\alpha}\ddot{\alpha} + ... = L(t)$$ and $$ S_{\alpha}\ddot{h} + I_{\alpha}\ddot{\alpha} + ... = M(t)$$
the cpupling term $S_{\alpha} = mx_{cg}$ which alterns both $\omega_h$ and $\omega_{\alpha}$, and more importantly, the model content:
	Forward CG leads to weaker pitch participation
	Aft CG leads to stronger pitch motion.

This directly affects frequency prximity and which more interacts with buffet. 

## C.G and phase relationship

CG location also affects the relaitv phase between motion and aerodynamic forcing. Because it changes the intertia and coupling, it alters how quickly the structure responds to aerodynamic loads. 

This shifts the phase $\phi_{M}$ between $M(t)$ and $\dot{\alpha}(t)$, which directly controls $$W \propto sin(\phi_M)$$Hence, small shifts in C.G can move the system from:
	$sin(\phi_M) > 0 \rightarrow$ lock-in possible
	$sin(\phi_M) < 0 \rightarrow$ damping
This is why the CG location is a critcal aeroelastic design variable


	
	