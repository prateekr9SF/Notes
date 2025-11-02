The aviation industry is responsible for about 3% if anthropogenic climate change. The three main pathways towards a more sustainable aviation industry are: aircraft technology, alternative fuels, and operational improvements. 

This thesis focuses on operational improvements, which are an attractive pathway due to their relatively short implementation horizon and lower cost. Specifically, the thesis focuses on potential fuel inefficiency during the cruise phase of flight, which is responsible for the majority of fuel burn and emissions. 

The framework used observed ADS-B trajectories, and generates four alternative cruise trajectories for each observed flight with respect to weather: 
	1. A fully fuel optimal trajectory
	2. A horizontal optimal trajectory
	3. A vertically optimal trajectory
	4. Speed optimal trajectory

The fuel burn of each of these alternative trajectories is the computed using BADA4 and compared to fuel burn of as-flown trajectories, defining fuel inefficiency metrics. 

Results show that the aggregate fuel burn saving potential of fully optimal routing is 8.67% with the benefit of isolated horizontal, vertical and speed optimizations being 3.9%, 3.27% and 2.62%, respectively. 

## Operational improvements as Aviation $CO_2$ Mitigation Strategy

Operational improvements are commonly identified alongside aircraft technology advancements and sustainable aviation fuels as one of the main strategies to reduce the climate impact of air transportation system. 

The Waypoint 2050 report by by the Air Transport Action Group (ATAG) estimates the overall contribution o operational improvements towards $CO_2$ emissions reduction by 2050 to be between 7 and 10% while the Report on Feasibiity of a Long-Trem Aspirational Goal for International Aviation by the ICAO gives a wider range of 4% to 11% depending on the scenario. 

Even though operational improvements by themselves are not sufficient to achieve the ambitious climate goals set by the industry, they are a crucial part of the solution as they can be implemented system-wide much faster than aircraft technology adcancements and alternative fuels. 

Simultaneously, these improvements can also facilitate the integration of new technologies and fuels by reducing the overall demand of the air transportation system. 

Operational improvements are an umbrella term for improvements in airport operations and the associated infrastructure, and efficiency improvements in the mission of each flight from gate to gate, with the latter assumed to account for the majority of the potential impact on the overall system operational efficiency as most of the aviation system's fuel burn occurs during the flight. 

Of the fuel burnt during gate-to-gate operations, the cruise phae is the most fuel-intensive. Somine et al estimated that 70.6% of fuel burn occurs during the cruise phase. For this reason, operational improvements in the cruise phase are of particular interest due to their high potential for fuel savings. 

## Fuel-optimal cruise and enabling technologies

The cruise of an aircraft is considered fuel-optimal when the aircraft follows a 4D trajectory that minimizes the total fuel burn between the beginning and end of the cruise phase. A 3D trajectory is a trajectory in space and time, meaning that the horizontal, vertical and speed profiles of the trajectory may be subject to optimization in order to save fuel. 

## Cruise Fuel-inefficiency

An inefficiency, by definition, is a deviation from the optimum and an optimum requires an objective function to be defined. In the context of crusie optimization, these exist various possible objectives including the minimization of cruise distance, time, operational cost or fuel burn which may be at odds with one another.. 

Adapting the definition of an inefficiency metric from Reynolds, cruise fuel ineffiiciency can be defined as:

$$ Fuel-inefficiency (\%) = \frac{As flown cruise fuel burn - Fuel optimal cruise fuel burn}{Fuel-optimal cruise fuel burn} \times 100
$$

In addition, optimization can be constrained to only certain dimensions of the 4D trajectory in order to decompose inefficiency into different components which many be driven by different underlying causes. Horizontal cruise fuel-inefficiency can be defined using the different between the as-flown cruise fuel burn and the fuel burn of the horizontally optimal cruise trajectory. 
$$ Horizontal-inefficiency (\%) = \frac{As flown cruise fuel burn - Horizontally optimal cruise fuel burn}{Horizontally-optimal cruise fuel burn} \times 100
$$

Vertical cruise fuel-inefficiency can be defined using the difference between the as-flown cruise fuel burn and the fuel burn of the vertically optimal cruise trajectory. 

$$ Vertical-inefficiency (\%) = \frac{As flown cruise fuel burn - Vertically optimal cruise fuel burn}{Vertically-optimal cruise fuel burn} \times 100
$$

Finally, speed cruise fuel-inefficiency can be defined using the difference between the as-flown cruise fuel burn and the fuel bur of the speed-optimal cruise trajectory

$$ Speed-inefficiency (\%) = \frac{As-flown-cruise fuel burn - Speed-optimal cruis- fuel-burn}{Speed-optimal-cruise-fuel-burn} \times 100
$$
