## Abstract

The development of a wing/body/nacelle/pylon/horizontal-tail configuration for a common research model is presented, with a focus on the aerodynamic design of the wing. Here, a contemporary transonic supercritical wing design is developed with aerodynamic characteristics that are well behaved and of high performance for configurations with and without the nacelle/pylon group. The H.T is robustly designed for dive Mach number conditions and is suitable sized for typical stability and control requirements. 

The fuselage is representative of a wide/body commercial transport aircraft; it includes a wing-body fairing, as well as scrubbing seal for the horizontal tail. 

## Introduction


The TWG addressed and debated features that characterize the CRM configuration and model. First was discussion of a conventional, tube/wing configuration versus a hybrid or blended wing/body configuration. It as decided to forgo flap support fairings and winglets, though future integration of each should be considered. Additionally, trailing edge concepts to reduce drag, generally including varying degrees of bluntness, are also not included in the name of simplicity it was acknowledged that an entire line of study could center on trailing-edge design and modeling. Finally,  a design Mach number of 0.85 was established; there was much discussion on this topic with most interest falling between 0.80 and 0.90. 

## General layout and detailed geometry description

After much discussion, the SFW TWG agreed that the CRM should be based on a transonic transport configuration designed to fly at a cruise Mach number of 0.85, with a nominal lift condition of $C_L:0.50$ , and at a Reynolds number of 40 million per reference chord. They also specified that the wing should have an aspect ratio of AR:9.0 and a taper ratio of $\lambda: 0.275$. Additionally, the span should be sized accordingly to integrate into an existing fuselage model. 

The figure illustrates the side-of-body nominally at 10% semi-span and the Yehudi break occurs at the 37% station. These data correspond to a nominal 1-G wing at cruise. The TE thickness is non-zero to accommodate a minimum-gauge model fabrication constraint of 0.014 inches at the wingtip this results in a 0.48% thick TE base.  

The outboard wing carries supercritical airfoil sections with about 1.5% camber. Fig. 6 shows the wing's twist distribution and indicates that the wing is washed out about 8 degrees from side-of-body to wingtip. 

## Aerodynamic design

Based on input from the SFW TWG, a contemporary supercritical transonic wing has been designed for the CRM. The fuselage is representative of a wide-body commercial transport aircraft; it includes a wing-body fairing as well as a scrubbing seal for the horizontal tail. 

In addition to the geometric criteria discussed in the previous section, the TWG requested a wing design suitable for a flight condition oof 0.85 Mach, $C_L: 0.50$ , and a chord Reynolds number of 40 million. Furthermore, this wing design should exhibit fairly high performance over a reasonable neighborhood of the design point (i.e., not be a single-point design). For example, between step climbs, a typical commercial transport will experience lift coefficients that range on the order of $\pm 0.02$ about its nominal cruise point, as the aircraft burns fuel at a given altitude.  When a certain amount of fuel is burned at that altitude, the aircraft will climb to the next allowable discrete altitude, and the process repeats. Additionally, the wing design must accommodate a 1.3Gs to buffet criteria; and the list of requirements continues. 

Another attribute worth noting is that a typical airline will fly aircraft at a higher Mach number than that of the optimum range condition: burning 1% more fuel. While range factor is also influenced by the specific fuel consumption of the engines and the aircraft structural weight, in this context where only aerodynamic performance is known, we use a maximum ML/D as a surrogate for maximum range. Hence, we seek a wing whose design-point ML/D is within 1% of its maximum value. 

The approach taken here is to first develop a high-performance wing in the presence of only the fuselage, then after that fact, integrate the nacelle/pylon group without introducing undesirable installation effects. This represents a step backward relative to our current design practices for under-wing mounted engines but nonetheless this approach was required to best satisfy teh requirements of the TWG. 

Numerous multipoint optimizations were conducted that included a range of Mach and lifting conditions. For example, a typical 5-point optimization included (M,$C_L$) values of (0.85, 0.50), (0.85, 0.48), (0.85, 0.52), (0.84, 0.50) and (0.86, 0.50). These optimizations were conducted with constraints on wing thickness and spanload distributions. The objective function of these optimizations included a blend of weighted drag minimization and target pressures. Once these optimizations were completed, the resulting wing geometry was extracted from the grid and projected on the 21 defining stations. Later, this wing definition was surfaced to create.an IGES representation of the geometry.
![[Screenshot 2025-10-27 at 5.02.10 PM.png]]
A fairly comprehensive set of flight conditios surrounding the design point were analyzed. The Fig 14 (OVERFLOW results) shows the ML/D trend lines for five different Mach numbers as a function of lift coefficient. The lage blue dot at $C_L:0.50$ on the M:0.85 trendline highlights the design point. Note that by observation, it appears that the maximum $ML/D$ point occurs somewhere near $C_L:0.47$ and M:0.85. This max $ML/D$ point is shown as the maroon in the figures below:

![[Screenshot 2025-10-27 at 5.06.17 PM.png]]![[Screenshot 2025-10-27 at 5.06.29 PM.png]]Also provided in these figures is the 99% max ML/D contour line for reference. Note that the CRM design point falls within this contour. The figure above shows a point (green dot) where an airline might trage 1% fuel urn for an additional 0.006 in cruise Mach number. 

The H.T has been been designed with consideration given to be robust at dive Mach number conditions; it is suitably sized or typical stability and control requirements. The general layout of the horizontal tail has a trapezoidal planform with a quarter chord sweep of $37^0$ , a taper ratio of 035, a mean aerodynamic chord of 184.7 inches, a span of 840 inches and an area of 1,000 $ft^2$. The H.T is defined with two symmetric airfoil sections, a 10% thick at the plant of symmetry and an 8% thick airfoil at its tip. The incidence of the tip section is twisted $3^0$ leading edge up relative to the root airfoil to provide adequate washout for this downward-lifting surface. 

In addition to the airfoil stack, a hinge line is specified for the horizontal such that its contact with the side of the fuselage remains sealed. For reference, the WBNPH configuration with C.O.G position at about 28% mean-aerodynamic chord is in static trim for an $iH=0.0^0$ per TRANAIR solutions of the Figure below. ![[Screenshot 2025-10-27 at 8.20.46 PM.png]]