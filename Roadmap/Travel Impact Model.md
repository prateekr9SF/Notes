

The Google Travel Impact Model is google's Large-scale aviation emissions estimation framework used to compute per-flight and per-passenger CO_2 emissions. Its output powers:

1) Google Flights emission labels
2) Google Travel sustainability indicators
3) Aggregate analysis of aviation's climate impact across millions of flights. 


At its core, TIM answers one question at a planetary scale:

Given a specific flight, aircraft type, route, and load factor, how much $CO_2$
 should be attributed to each passenger. 

## Why TIM

Before TIM, most public emissions calculators relied on:
	Average distance-based factors
	Coarse aircraft technologies
	No operational realism

Tim aims to rely on:
	Flight-specific instead of distance bins
	Aircraft specific
	Operational realistic
	Scalable to global traffic
	Transparent and updatable
## Fuel burn model: Core of TIM

TIM does not simulate CFD or trajectory optimization. Instead, it sues physics-informed performance modeling, largely built on:
	Public aircraft performance database
	Empirical fuel burn curves
	Phase-of flight breakdowns.

### Typical structure

Fuel burn is computed as: $$ m_{fuel} = m_{taxi} + m_{cruise} + m_{descent}+ m_{reserve} $$
where:
	Cruise dominates long-haul emissions
	Climb dominates short haul sensitivity
	Taxi and reserve matter for short sectors. 
Importantly, the model scales fuel bur with distance non-linearly. 
Short flights look disportionately "noisy" per km. 

### Per-passenger allocation (critical step)

Once total fuel bur is estimatd, TIM converts aircraft fuel -> passenger $CO_2$ using:

1) Load factor modeling:
	1) uses historical and airline-specific averages
	2) Adjusts emissions per pasenger accordinly
2) Cabin class weghting
	1) Premium seats are assigned higher emissions
	2) Economy seats get lower per-seat allocation
This is why Google Flights can say:
	"This fligh emists 12 % less CO_2" than typucal

## Outputs

TIM produces:
	total flight $CO_2$
	$CO_2$ per passenger
	Relative efficieny scores
	Percentile comparisons (better/worse than average)

## What TIM does really well

	Google publishes:
		Methodology blogs
		Peer-reviewed validation work
		Sensitivity analyses
## What TIM deliberately does not do

No design sensitivity
No mission optimization


## Why TIM matters for aviation decarbonization

TIM has quietley changed the landscape

	1) Consumer pressure:
		1) Airlines now see emissions displayed next to ticket prices. 
		2) Efficiency becoems a market signal
	2) Policy relevance
		1) TIM-style models inform scenario analysis
		2) Used in net-zero pathway discussion
	3) Benchmarking baeline reality

## Limitations and opputunities

TIM:
		Assumes today's aircraft
		uses static performance curves
		Cannot capture structrua-aero-propulsive coupling
	High-Fidelity MDO frameworks are the missing upstream layer:
		TIM estimates impact
		MDO predicts how to change impact. 
Bridging those two is where real decarbonization leverage lives. 
	