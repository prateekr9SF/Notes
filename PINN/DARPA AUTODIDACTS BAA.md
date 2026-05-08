
Seeks innovative proposals for the data-informed development of generalizable models and principles for aeronautical design and the optimal control of turbulent systems. 

Proposed research should investigate innovative approaches that enable revolutionary advances in science, or systems. Specifically excluded is research that primarily results in evolutionary improvements to the existing state of practice. 

## Introduction

AutoDIDACTS seeks to demonstrate and validate new data-informed paradigms for design exploration and optimization across various regimes of aeronautics and turbulent control problems of relevance to the DoW. 

The principal objective of this program is to demonstrate the use of precision ground-truth experimental data to arrive directly at [[Macro-scale design principles]] and [[Surrogate]] models that can guide aeronautical design in various regimes of relevance of the DoW. 

Of particular interest to this program is the development of data-informed design principles and models that combine high predictive accuracy with [[Generalizability]] across wide parameter regimes, multi-parameter design optimization, and inverse design paradigms. 

To achieve its objectives, AutoDIDACTS will require teams to combine expertise in

1) Compact and tunable experimental simulators of turbulent flow phenomenology to generate precision ground-truth data
2) Data-informed techniques for discovery of predictive macro-scale design principles an surrogate models
3) Design and development in relevant topic areas for demonstrations of end-of-program challenge problems as described below. 

## Background and Limitations of the Current State of the Art


Despite the long-standing need for rapid and efficient means of exploration and optimization in aeronautical design, progress in this field has been stymied by key fundamental and technical challenges. 


DNS of the Navier-Stokes equation-based approaches are limited to modeling flow problems at low $Re$ , far from the regime of turbulence that are relevant to most aeronautical design problems. 

Coarse-grained models such as LES and RANS formalism are limited by ad hoc and parameter-specific approximation techniques that degrade both computational accuracy and generalization.

At a fundamental level, these coarse-grained approaches are hindered by the intractable, and often unknown, microscopic mechanism governing dissipation at the smallest scales as well as the strongly nonlinear and scale-invariant structure of  turbulent flow problems. 

As a result, these approximation techniques therefore require the use of empirical, quasi-equilibrium, and linearized closure models that are ill-suited to describe the wide dynamic range of length, time, and energy scales that are relevant to the system.  

Due to these reasons, computational aerodynamic techniques are poorly suited to design exploration or multi-objective optimization across a wide parameter range. See [[Progress towards CFD for full flight envelope by Tinoco]] and [[Status, emerging ideas and future directions of turbulence modeling research in aeronautics]]


On the other hand, empirical measurements in wind-tunnel facilities have their own set of limitations in the context of aeronautical design exploration. SoA wind tunnels that can consistently create turbulent flow conditions at high Re and high Mach numbers are prohibitively expensive to construct and maintain. 

The transient nature of the measurements at these facilities also limits the quality and volume of data that can be accrued over the duration of  a single experimental run.  Some of the key limitations are:
1) often, the introduction of flow, pressure, or heat sensors on the flow surfaces alters the very nature of the turbulent flows they are intended to measure. Due to these effects, the interpretation of data often requires model-dependent calibrations, scaling functions, and correctional factors. 
2) The measures of the flow fields are limited to 1-dimensional or 2-dimensional cross-sections at select locations, and the acquisition of volumetric data is a prohibitive challenge. 

As a result of these limitations, such facilities have limited utility for design parameter exploration, rapid design refinement, or rigorous validation of designs for most applications relevant to high Re or large M flows. 


More recent AI-based approaches have south to amalgamate computational modeling with sparse empirical measurements through physics-informed neural networks, deep learning, neural operators, and other data-informed modeling algorithms. These approaches promise to be powerful techniques for learning hitherto unknown functional mappings between infinite dimensional spaces based on sparse experimental measurements. 

Despite the impressive growth of such approaches for design exploration and optimization, there remains key challenges that are yet to be addressed. 

1) For instance, the black-box nature of these algorithms often makes it challenging to interpret the outcomes of these algorithms or to trace such outcomes to established scientific principles. 
2) The quality, precision, and volume of training data that are required to achieve a specified fidelity of predictive outcomes are often difficult to quantify, and inconsistent outcomes result from even minor modifications to the training data. 
3) A vast majority of such data-informed approach have relied on computational data as feed-stock for the data-informed algorithms, thereby propagating the inherent flaws of the computational algorithms to the outcomes. 
4) Further, the predictions of these algorithms can dpend crucially on the choice of the constraints, objective functions, and parameterization of the system, thus constraining the range, fidelity,and robustness of design expliration or multi-objective optimization. 


As has been observed in multiple contexts across regimes of aeronautical design - flow low-Re number desgn of MAVs, to predictive modleing of transonic and unsteady flight regimes, to multi-objective optimization of supersonic or hypersonic vehicles - a common underlying theme across these aforementioned approaches has been the lack of accurate, predictive, and generalizable macroscale design principles that can guide design exploration and optimization. 


While heuristic design principles do exist in limited regimes, these are constrained  in utility to early-stage conceptual analysis due to the numerous idealizations, approximations, and assumptions inherent to these principles. 

As a cumulative result of the limitations of these various approaches, aeronautical design innovation has been largely constrained to incremental modifications of established designs and optimization over narrow regimes of operating conditions. 

This state of the field stands in the stark contrast to the occasional, and often serendipitous, discovery of novel architectures such as the toroidal propeller and bio-inspired aeronautical designs with substantially enhanced aerodynamic and acoustic properties beyond the conventional paradigms. 

These latter examples offer tantalizing glimpses of a large and unexplored space of aeronautical design innovation with significant performance enhancements over the current SoA. 

What is currently lacking is a systematic and formal set of predictive and generalizatble deign principles for the efficient exploration of this design space. 

## Program Description/Scope

Building upon recent successes in the data-informed development of accurate and generalizable microscale turbulence models [[DARPA-PA-23-03-13, Automated Prediction Aide by Quantized Simulators]]., AutoDIDACTS wil enable the data-informed discovery of macroscale design principles and emergent surrogate models that can directly inform aeronautical design exploration and optimization witout the intermediary bottleneck of computing microscopic velocity flows. 

While seminal heuristic principles of aeroautical design do exist, such as the lifting line theory, vortex lattice models, or the area rule, these models are currently limited in generalizability due to the numerous assumptions, constraints, and approximations underlying these principles. 

Proposers may orient their efforts in Phase 1 of this program either towards:

1) the development of macroscale design principles that are far more generalizable and exhibit greater preditive capability across flow regimes and boundary conditions or
2) the development of predictive surrogate models that are amenable to design exploration and optimization across a wide class of airfoils, flow conditions and multi-objective constrains

The program relies on the synthesis of the following insights:
1) The existence of universal, emergent principles governing macro-scale design and control of turbulent flows
2) the development of compact, highly tunable turbulence simulators to accrue large volume of high-resolution multi-scale data across orders of magnitude in parameter space. 
3) the use of such data for the automated discovery of macro scale design principles. 

[[Emergence of macroscale principles in complex scale-invariant dynamical systems ]]

## Program Structure

Phase 1 will focus on the development and accumulation of precision ground-truth data in the propsoed regimes of parameter space and the use of such data to develop macroscale principles and surrogate models.

During this period, performers will:

1) Develop, calibrate, and demonstrate the acquisition of precision ground-truth flow data using high-throughput turbulence simulators. 
2) Develop algorithms for the automated discovery of macroscale principles and surrogate models using such data
3) Demonstrate the accuracy and generalizability of the developed models as per the Phase 1 metrics below.  

## Performance metrics

The performance metrics for the data-informed design principles and surrogate models are given below. 

1) Generalizability of models and/or design principles > 100x in parameter space. For the purposes of this solicitation, the range of paramter space can depend on the particular application, topic area of challenge problems, or scope of the proposed effort. This can be interpreted to include generalizability across variations of a single paramter such as Reynolds number, turbulence structure function, etc, or a combination of parameters such as Mach number x Specific Impulse.
2) Model accuracy > 95 %. Model accuracy will be determiend by independent government teams via comparisons to direct numerical simulations, calibrated measurements in established wind-tunnel facilities, and a combination thereof. 

# Technical areas

The primary focus on AutoDIDACTS is the data-informed discovery of macroscale design principles and emergent surrogate models that can directly inform aeronautical design exploration and optimization. 



Key challenges to be addressed include:

1) Rigorous uncertainty quantification and assimilation of ground-truth experimental data into AI-based training models. 
2) Interpretability of the macro-scale design principles and surrogate models in terms of established scientific principles
3) Demonstration of universaility (or rigourous bounds on the generalozability) of the macroscale design principles and surrogate models. 


Proposers must consider these programmatic objectives when justifying their proposed approach for Phase 1 of the program. 

Proposers must provide a description of their algorithms that will be employ to construct their macro-scale surrogate models and design principles, the manner in which the accuracy and generalizability of these models will be evaluated, and the interpretability of these models, i.e, the manner in which the predictions of these models can be traced back to the fundamental principles. 

At a minimum, the proposals must include ...

## Low-Re regimes

## Transonic and transitional flow regimes

Another area that is currently in need of predictive and accurate design principles. In this regime, the combination of subsonic and supersonic flows, shock wave-boundary layer interactions, dual and competing roles of in-viscid and viscous flow contributions and other factors lead to highly complex and nonlinear flow phenomenology that has remained resistant to predictive and generalizable models. See for example [[A review of recent developments in the understanding of transonic shock buffet]], [[Towards designing with three-dimensional bumps for lift/drag improvement and buffet alleviation]] and [[Active control of transonic buffet flow]] and [[Towards extending the aircraft flight envelope by mitigating transonic airfoil buffet]]

Challenge problems in this topic area must include the demonstration of passive, active, or adaptive techniques to mitigate transonic buffet, aeroelastic surrogate models with improved predictive capabilities in unstable regimes, and low-latency optimal control techniques for expanded flight envelopes. 

