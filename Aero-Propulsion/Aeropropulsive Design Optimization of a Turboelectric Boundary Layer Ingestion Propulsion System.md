## Introduction

Betz had previously shown that BLO propulsion systems could have a propulsive enfficiency of greater than 1, which it an ill defined measurement for BLI, so SMith developed a new power-based metric to evaluate the performance of BLI propulsion systems called the power saving coefficient (PSC): $$ PSC = \frac{Pw\tilde{r}_{shaft} - Pwr_{shaft}}{Pw\tilde{r}_{shaft}} $$

Significant further work by Drela (add ref 6), nothing the difficulty of traditional thrust/drag force accounting for BLI systems, proposed a unified power balance accounting scheme that allowed the calculation of the power saving coefficient in a consistent and well dfined manner. 

A number of conceptual design studies have examined the aircraft level benefits of BLI propulsion system systems (add refs), considering a wide range of fuselage and propulsor configuration. The findings of these various papers demonstrated the potential for BLI to offer significant reductions in aircraft fuel burn, however these conclusions were based on uncoupled models of the bLI syste. 

This paper focuses on NASA's STARC-ABL concept, which utilizes a BLI propulsion system with a mostly conentional tueb-with-wing layout. 

The STARC-ABLS propulsion system is a turbo-electric design consisting of two under-wing turbofan engines with generators attached that send power to an electric motor driving the aft-mounted BLI propulsor. 

Given the layout of the populsion system, one of the central design questions is relative size of the two propulsor types to get the best aircraft level performance.

### Propulsion model 

## 1D Cycle Model: pyCycle

The propulsion model used is a 1D thermodynamic cycle model, built with pyCycle[22,23]. pyCycle is a modular cycle modeling capability similar to the industry standard NPSS (24) but with the added feature of offering analytic derivatives for use in optimization applications. 

Propulsion models are build up from cycle elements such as Compressor Turbine, Combustor, Nozzle, etc. 

The 1 dimensional propulsion model requires scalar flow quantitates as inputs, but the aerodynamic analysis computes the flow quantities as a non-uniform distribution over a 2D plane. So at te interface between the aerodynamic analysis and the propulsion model, the 2D data needs to be averaged into equivalent 1D values, but it is important for this process to be done in a conservative fashion so that the correct net force on the boundary is retained in both analyses. 


There are a number of different approaches to this averaging, which conserve different flow quantities. Livesey compared a number of different methods from the perspective of computing scalar values from rake data measured in an experiment (25,26), concluding that the entropy conserving approach was the most useful in that context because that ensured that physically meaningful pressure loss coefficients would be computed when the averaged values wee compared at multiple axial locations. 

In this application, the interface plane represents a transition from one analysis to another and the principal concern is that the net force on the interface plane is the same between the two analyses. The forces are governed by the static pressure and momentum flux through the interface plane so these are the quantities we seek to conserve. 

## BLI Propulsor Model




