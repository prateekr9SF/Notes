
## Abstract

Hydrogen aircraft have the potential to achieve more significant climate impact reductions at a lower cost than aircraft powered by biofuels or other drop-in sustainable aviation fuels. Nevertheless, even as a liquid, hydrogen requires four times more volume than kerosene to store the same energy. 

Companies and researchers have suggested that the blended wing body configuration is well-suited for to hydrogen because it can efficiently store large fuel tanks. However, nobody has quantified this claim, at least publicaly. 

We address this gap by comparing optimized kerosene and hydrogen versions of blended wing body and tube and wing aircraft. 

Our models predict that, with ambitious hydrogen tank technology assumptions, a hydrogen blended wing body has a 3.8% energy penalty compared to a kerosene blended wing body.  In contrast, the energy penalty for a tube and wing is 5.1%. 

These results suggest that the blended wing body configuration is slightly better suited to hydrogen than a tube and wing. However, the conclusion breaks down under less optimistic scenarios where [[lightweight conformal liquid hydrogen tanks are unavailable]]. 

Nonetheless, the energy penalties of switching the two configurations to hydrogen have a similar order of magnitude. Any kerosene blended wing body fuel burn benefit over a tube and wing also applies to hydrogen versions. As a result, kerosene blended wing body technology developments, such as maturing the structural design of the noncircular pressurized passenger cabin, remain valuable for future hydrogen-powered aircraft. 

## Introduction 

Climate change is driving renewed interest in hydrogen-powered aircraft because they emit no $CO_2$ in flight. These aircraft can decrease the $CO_2$ equivalent emissions by 50-99% (add ref) compared to kerosene-powered aircraft. 

With the prospect of having to meet stricter regulations, large aerospace companies, including Airbus, CFM international, Pratt and Whitney and Rolls-Royce, have announced hydrogen projects. 

At ambient temperature and pressure, hydrogen is a gas with far too low density to fit on an aircraft-its storage would require hundreds of times the volume of the aircraft. 

To overcome hydrogen's low volume at ambinet conditions, it can be compressed to high pressure or liquefied by cooling it to 20K. Compresed $H_2$ tanks weight 5-10 times more than the $H_2$ they contain, while liquid $H_2$ tanks weigh the same to twice as much as the hydrogen they store (add ref). Thus, liquid hydrogen storage is the most promising solution for long-range aircraft. 

Liquid hydrogen's low temperatures require tanks with low surface-area-to-volume ratio to reduce the heat entering the cryogenic fuel. This, in combination with hydrogen's larger volume requirements, means that fuel can no-longer be stored in the wingbox, as kerosene fuel is today. 

A common solution for tube and wing configuration is to store the $H_2$ in fuselage tanks (add ref). One popular fuselage packaging solution that allows the tanks to be as close to a sphere as possible because they use the full fuselage radius. However, this solution still increases the aircraft's weight and drag. 

Researchers have found a wide range in the energy consumption difference of hydrogen-powered TW aircraft compared to kerosene powered TWs, primarily driven by tank and weight assumptions (add ref). 

Mukhopadhaya and Rutherford (add ref) predict an energy increase of 8-20% for a hydrogen turboprop compared to kerosene and 11-36% for a narrow body. They assume tank gravimetric efficiencies of 20 and 35%. 

Maniaci (add ref) finds that kerosene and $H_2$ versions of a 747-sized aircraft use the same amount of energy. Verstrate (add ref) estimates 10% energy savings for a long-range transport aircraft with optimistic tank weight assumptions

In recent decades, BWB designs have matured (add ref). Fuel burn reduction estimates range from 15 to 50% compared to T&W aircraft (add ref). In collaboration with Cranfield Aerospace and the US AFRL, NASA and Boeing extensively flight tested scale models of potential BWB configurations. 

They pushed the flight vehicles to the edges of the flight envelope, particularly in the low-speed flight regimes. 

A challenge inherent to BWBs is containing pressure loads in a passenger cabin with noncircular cross-section. The [[PRSEUS]] project, carried out by NASA and Boeing, tested a possible solution of combining the skin, stringers, and frame into a single composite structure [[PRSEUS]].

While TW configurations have become standard for transport aircraft, hydrogen's unique storage requirements may incentivize new configurations in ways that kerosene has not. 

A $H_2$ BWB configurations is often suggested as a promising solution because it might efficiently package large hydrogen tanks. Airbus proposed a $H_2$ BWB concept in 2020 (add ref), pointing to its large storage area. For the same reason, JetZero argues that there is a compelling case for hydrogen-powered BWB (add ref). Winnefeld [[Modelling and Designing Cryogenic Hydrogen Tanks for Future Aircraft Applications]] speculate the BWBs enable more flexible hydrogen tank integration than a conventional TW configuration, which could make them a desirable hydrogen aircraft confguration. 

Karpuk et al (add ref) design kerosene- and hydrogen-powered BWBs and discover challenges efficienctly integrating cylindrical tanks. They estimate that the $H_2$ BWB uses 27% more energy than the kerosene BWB. However, they do not estimate a similar value for TW that could be compared with the BWB results. 

Guynn (add ref) study a hydrogen fuel cell BWB, but do not investigate the impact of $LH_2$ tank integration. 

Wilod Versprille (add ref) explores $LH_2$ tank packaging in a BWB, but does not comment on the impact of tank packaging on BWB's performance. 

Researchers have yet to quantify the benefit of the BWB configuration compared to the TW for $H_2$-powered aircraft. In this work, we seek to answer that question by optimizing kerosene-and $H_2$-powered versions of each configuration using our conceptual aircraft design tool. 

For each configuration, we quantify the change in energy consumption, a fuel-agnostic efficiency metric , when the design is adapted from kerosene to hydrogen. By comparing the BWB's change in energy usage to the TW's, we can determine if switching to hydrogen incentivizes the adoption of the BWB configuration. 
High fidelity models would be necessary for a direct fuel burn comparison between the two configurations, particularly given the limited empirical BWB data. Instead of a direct comparison, we study the relative performance of each configurations's hydrogen-powered version to its kerosene-powered counterpart. This compensates for some of the modeling errors. 

The mission requirements are as follows:
	The design mission is 5,500 nmu with a paylod of 116,000 lbs (a maximum of 420 passengers), approximately the Boeing 787-9's maximum range at its maximum payload. 
	
	Cruise is at Mach 0.8 and 35,000 ft. The selected cruise altitude is the upper bound of the engine model. The optimal cruise altitudes of the two configurations might differ, but we anticipate that this difference would have small effect on the conclusions. 

	The mission fuel includes the fuel from the takeoff, climb, cruise and descent phases. The total fuel required incldues the mission fuel pls the fuel for a 200 nmu reserve mission and 30 min loiter. The total fuel also includes an additional 6% to account for variabiity in engine performance and unreachable fuel. 

## Conclusions

We investigate the argument that the BWB configuration naturally lends itself to being powered by hydrogen becasue it can efficiently store large volumes of hydrogen fuel. To do this, we design kerosene and hydrogen versions of conventional TW and BWB configurations. We determines how well each configuration adapts to hydrogen by comparing the energy consumption of the hydrogen verson of each configuration to the kerosene version. 

The BWB configuration is marginally better at adaptiving to hydrogent duel tha the cenventional TW configuration. The $_2$ BWB uses 3.8% more energy than the kerosene BWB baseline, even with ambitious conformal $H_2$ tank gravimentric efficiency assumptions. 

The hydrogen TW consumes 5.1% more energy than its kerosene TW baseline. 

$H_2$ delivers the same energy as kerosene but with 1/3 the weight. The kerosene BWB as a lower fuel fraction than the kerosene TW, so the kerosene BWN does not benefit as mcuh as the TW from the $H_2$'s high energy per mass. 

The energy consumption penalty from integrating $H_2$ into the BWB is  similar to the TW's penalty relative to the amount each configuration benefits from $H_2$'s high energy per mass. 


We evaluate the robustness of these conclusions to uncertainty in the tank weight, empty weight and drag. The BWB results are less sensitive than the TW to all the variables we test. 

This is partially due to th BWBs greater $L/D$ because its results in smaller thrust increases (and this energy consumption) for a given increase in weight.  It is also due t the BWB;s integration of the tanks into a lifting surface. When additional fuel is required, the TW configuration's fuselage must be extended to make room for more tank volume, which adds drag and weight. The size of the wing must then increase to support to the extra weight, which adds further weight and drag. This requires more fuel, leading to a vicious cycle. 

Increasing the belding region size of the BWB to contain more fuel already conrresponds to an increase in wing area, so the net increase in energy consumption is not as high as for the T&W. 

## Future work

More work is needed to understand the tradeoffs between the TW and BWB configurations for $H_2$-powered aircraft. While the $H_2$ storage location in TW is straightforward, the BWB offers many tank integration possibilities. 

Future work should investigate alternative tank packaging solutions, particularly in an aero-dynamic shape optimization context, while including the impact of design decisions on aircraft sizing. 

Despite the BWB showing a slight advantage, these results suggest that BWBs may not be the silver bullet for hydrogen storage that some expect. Rather, they indicate that BWB and TW aircraft have similar energy penalties when switchin from kerosene to hydrogen. This means that a BWB would just as appealing when powered by hydrogen as kerosene. As a result, BWB technology maturation can benefit the futute of aviation whether or not hydrogen becomes th eprimary fuel. 








