## Abstract

Three MDO architectures are described. The key distinguishing characteristic of the three fundamental approaches to MDO formulation discussed here is the kind of disciplinary feasibility that must be maintained at each optimization iteration. 


## Introduction

In part, the genesis of the ideas given here was to find ways to exploit parallel computation in nonlinear programming. We turned to reformulating the problems because, in our opinion, the design of parallel algorithms for general nonlinear programming has not been very successful. 

The new IDF formulations we suggest here have the advantage of a coarse-grained parallelism naturally suited to a heterogeneous computing environment. 

We hasten to point out that the parallelism is not the only motivation for this formulations; indeed, even without parallelism, we expect IDF to be an attractive approach for solving MDO problems. 

The aeroelastic system in equilibrium is shown in the figure below. The two analysis disciplines involved are aerodynamics ($D_1$) and structures ($D_2$). The computational problems for these disciplines are generally solved by individual analysis codes. 

It is important to note that the figure shown below, and others like it portray a purely static view of the relationships between the components and do not imply a sequence of calculations. 

We call all of the maps $E \cdot F = G$ interdisciplinary mappings. They represent the coupling between disciplines and play a key role in MDO. We tacitly assume that each instance of an $E$ or an $F$ takes inputs from a single discipline and sends outputs to a single discipline. 

One way to handle instances of $E$ or $F$ that have more complex communication is to treat the subject mapping as a new discipline by itself. 

Note that the data passed between the disciplines in the Fig. may be considered compressed if $\mu_{21}$ and $\mu_{12}$ are much smaller vectors than $U_1$ and $U_2$ respectively. We call this reducing the interdisciplinary bandwidth. 

A multi-disciplinary analysis is achieved when:
	1) We have single discipline feasibility in aerodynamics and in structures. 
	2) The input to each corresponds to the output of the other via the interdisciplinary mappings. 

We call this situation multidisciplinary feasibility and it corresponds to the simulations in Fig. being in equilibrium, by which we mean that none of the values of the variables change upon execution of all mappings without regard to order. This is discussed further in [[Multidisciplinary Feasibility]]. 

It is possible to have single disciplinary feasibility in both aerodynamics and structures (we call this individual discipline feasibility). This occurs if the equations in each code are satisfied, but the input to one discipline does not correspond to the output of the other. This key observation plays an important role later when we present the individual discipline feasible (IDF) formulations for MDO. 

In aeroelastic optimization (the combination of structures, aerodynamics, and optimization) we generally have both aerodynamic design variables (shapes) and structured design variables (sizes and perhaps shapes). 

In our model, we lump all the design variables into  a single vector variables $X_D$. 

To appreciate the trade-offs between the various formulations of MDO problems presented later, it is necessary to know something about the size and difficulty of the underlying analysis disciplines. 

Obviously these factors depend on the problem, but we assume that the problem is sufficiently complex so that it cannot simply be overwhelmed with computing power.  

For example, a practical aeroelastic optimization for a three-dimensional configurations will involve a computational fluid dynamics code that takes hours of supercomputing time to execute a single analysis. 

The structural analysis code will typically be less costly, but may take a significant fraction of an hour. For either code, the amount of computing time is acceptable for engineering analysis. 
