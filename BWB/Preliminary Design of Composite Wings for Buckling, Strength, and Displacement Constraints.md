## Authors

Starnes and Haftka 1979

## Central takeaway

Composite wing structures can achieve lower structural mass by optimizing both laminate thickness and the relative proportions of the different fiber orientations. importantly, structural stiffness redistribution can satisfy additional displacement, twist, and buckling constraints with relatively small mass penalties. The paper also demonstrates why local structural constraints must be considered at the global wing optimization level. 

### Structural tailoring mechanism

- Laminate composition: The optimization varies the thickness of 0, 90 and a balanced $\pm$ 45 degree graphite-epoxy piles, rather than optimizing the total laminate thickness alone. 
- Directional stiffness: Increasing the proportion of 0 degree material improves wing bending stiffness, while $\pm$ 45 degree material becomes particularly important for panel buckling resistance. 
- Twist control: Wing twist constraints can be satisfied largely by redistributing material among laminate orientations rather than increasing total thickness. 
- Structural load redistribution: Chordiwse variation of skin and spar stiffness changes the internal load distribution, affecting stresses, buckling, and global deformation. 

## Optimization formulation

The authors minimize structural mass subject to a set of constraints. Here the design variables represent laminate thickness, par web thickness, and spar cap areas. 

The constrains include material strength, minimum gauge wing-tip displacement, twist, and panel buckling. 

The optimization employs the Sequential Unconstrained Minimization Technique (SUMT), using an extended interior penalty function and Newton's method with approximate second derivatives. 

### Scientific subtlety

Buckling constraints are specifically sensitive to changes in design variabels. The authors develop a hybrid conservative constraint approximation combining linear an reciprocal-variable approximations to reduce optimization errors. 

## Key quantitative findings

- Graphite-epoxy, strength + minimum gage + buckling -  1,612 kg
- Adding displacement constraint: 1624 kg; wing tip displacement reduced from 225 to 164 cm
- Adding twist constraintL 1722 kg; compared with 3,177 kg for aluminium
- Aluminium, adding twist to other constraints: Mass increases from 2623 to 3177 kg
- Refined graphite-epoxy design: Mass reduced from 1,722 to 1481 kg when all constraints are imposed. 

The authors describe the displacement reduction as achevable ith little additional mass, primrily through changing the relative proportions of 0 and 90 degree material. 

## Scientific subtleties

1) Buckling versus strength: Most wing panels are buckling-critical rather than strength-critical. Consequently, a strength-optimized laminate my be substantially different from a buckling constrained laminate. 

2) Local versus global optimization: A separately optimized wing panel can be lighter than the corresponding panel in the globally optimized wing, yet replacing that panel causes internal load redistribution and violations of strength and buckling constraints elsewhere. 

3) Structural redundancy: Increasing the stiffness of one component can increase load in another. This, local structural strengthening does not necessarily improving global constraint satisfaction.

4) Spar-cap tailoring: Boron-epoxy spar caps can be sized beyond their local strains requirements to relieve strains in surrounding wing skins, producing an overall structural benefit. 

5) Design-variable resolution: Allowing chordwise skin-thickness variation and spanwise spar variation reduces the fully constrained graphite-epoxy wing mass by approximately 14%, compared with only 2% for aluminium.


