preCICE has been developed as  a tool providing all functionality required for the realization of a plug-and-play multiphysics simulation environment based on a selection of existing single-physics solvers. 

In all these cases, a coupling tool that provides technical communication, data mapping between non-matching grids, and coupling iteration numerics in an easy-to-use way speeds up the development process. 

preCICE is not based on a client-server concept but implemented as a library providing direct communication between solver processes.

Out focus is clearly on bidirectional surface coupling as communication is prohibitively expensive for volume coupled problems. 

The current version of preCICE relies solely on input and output data of the involved single-physics solvers to setup a multi-physics coupling in the sense of an strong/implicit coupling $\rightarrow$ the build-in preCICE iterators stop if and only if the coupling conditions are fullfilled. This recovers the solutions of the monolithic (fully coupled) system of equations. 

## Other coupling tools

Among the first and for a long time the standard tool is the commercial software MPCCI that was first developed as a communication library for inter-code communication of surface data, but in the meatime has been extended with data mapping fuctionalities for non-matching grids at the coupling surface.  However, the [[Client Server]] approach limits the parallel scalbility. Coupling numerics comprise only simple schemes such as [[Aitken underrelaxation]]. 

ADVENTURE coupler is an open-source tool developed in Japan for general purpose computational mechanics system for large-scale analysis and design. Communication via the server doubles the number of necessary communication operations compared to a direct point-to-point communication between solvers, but the coupling server is an MPI paralle executable itselft such that there is no communication bottleneck at a single server process. 

EMPIRE is another open-source code relying on the client-server approach. It has been developed based on the same ideas as te preCICE predessor FSIce. It implements inter-code communication using MPI, sophisticated data mapping options for non-matching grids at the coupling surface, and quasi-Newton methods as well as Aitken underrelaxation for the iterative solution of the interface fixed-point equation. However, massively parallel simulations are not possible with EMPIRE. 

Summarizing the main features of preCICE compared to the mentioned tools, we can state that preCICE is open-source and not developed for use with dedicated solvers. 

it provides all components necessary for multi-physics coupling, i.e., technical intercode communication via MPI or TCP/IP, various methods for data mapping between non-matching grids, and efficient and robust coupling iterations based on quasi-Newton methods applied to interface fixed-point equations. 

To support paralle solvers, preCICE offers efficeint point-to-point communication without  having to go through a server instance. In contrast, to all mentioned coupling tools, preCICE features a high-level API, which makes integration into existing code minimally invasive and allows for a high flexibility at runtime. 


## Functionality

preCICE provides implementations for three main ingredients of a partitioned multi-physics simulation:
1) Iterative methods for solving an interface fixed point equation
2) Data mapping for interpolating data between non-matching grids at the coupling interface
3) implementation of the physical data communication between processes of several solver codes. 

[[Iterative solvers for interface fixed-point equations]]


[[Data mapping]]



[[Communication]]

