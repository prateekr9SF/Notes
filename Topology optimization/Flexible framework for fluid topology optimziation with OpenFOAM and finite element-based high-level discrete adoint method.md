I’ve got it. This paper is **“Flexible framework for fluid topology optimization with OpenFOAM® and finite element-based high-level discrete adjoint method”** by Alonso et al. Its emphasis is somewhat different from the large-scale structural topology-optimization papers we were discussing: its main contribution is a **modular fluid-topology-optimization framework**, rather than primarily HPC scalability.

### What the paper is trying to solve

The key difficulty identified by the authors is **sensitivity computation** in fluid topology optimization. Because the design variable is distributed throughout the design domain, sensitivities with respect to a potentially very large number of design variables are required. The authors therefore motivate the adjoint method as the practical way of obtaining these derivatives.

They distinguish between continuous and discrete adjoints. Continuous adjoints require deriving and implementing problem-specific adjoint equations, which becomes increasingly difficult for complex models such as turbulent, compressible, or non-Newtonian flows. Low-level discrete AD can automate differentiation, but the authors note that it can be non-intuitive and computationally inefficient. Finite differences are easier to automate but can substantially increase optimization cost.

### Their proposed solution

The interesting idea is to exploit the strengths of **two separate computational environments**:

**OpenFOAM → primal CFD**

**FEniCS/dolfin-adjoint → discrete adjoint and sensitivities**

**IPOPT → topology optimization**

OpenFOAM performs the finite-volume flow simulation, while an equivalent weak-form model is represented in FEniCS. The OpenFOAM solution is transferred into FEniCS, after which dolfin-adjoint automatically constructs the discrete adjoint and evaluates the sensitivities. IPOPT then updates the topology.

This is the paper's main conceptual contribution. The authors explicitly frame it as combining the efficient flow solution capabilities of OpenFOAM with the high-level automatic discrete-adjoint capabilities of FEniCS/dolfin-adjoint.

That architecture is **very relevant to how you describe CalTop**. The broader philosophy is similar:

> rather than developing every component of the optimization framework monolithically, specialized numerical tools can be coupled so that each performs the task for which it is best suited.

### Optimization loop

The computational sequence is essentially

ρ→OpenFOAM CFD→q→FEniCS→discrete adjoint→dJdρ→IPOPT→ρk+1.\rho \rightarrow \text{OpenFOAM CFD} \rightarrow \mathbf{q} \rightarrow \text{FEniCS} \rightarrow \text{discrete adjoint} \rightarrow \frac{dJ}{d\rho} \rightarrow \text{IPOPT} \rightarrow \rho^{k+1}.

The OpenFOAM state variables are converted to FEniCS variables. Dolfin-adjoint then assembles the adjoint problem and evaluates the objective, constraints, and sensitivities. IPOPT subsequently updates the design variables and repeats this process until convergence.

There is an important practical optimization here as well: the CFD solution from one design iteration is reused as the initial condition for the next, reducing the cost of subsequent flow solutions. The authors impose a maximum of roughly **500–2000 SIMPLE iterations per optimization iteration** in their examples.

### Parallelism

The framework supports several combinations:

OpenFOAMFEniCS1SerialSerial2ParallelSerial3SerialParallel4ParallelParallel\begin{array}{c|c|c} &\text{OpenFOAM}&\text{FEniCS}\\ \hline 1&\text{Serial}&\text{Serial}\\ 2&\text{Parallel}&\text{Serial}\\ 3&\text{Serial}&\text{Parallel}\\ 4&\text{Parallel}&\text{Parallel} \end{array}

FEniCS parallelism is invoked through MPI, while OpenFOAM parallel execution can be controlled independently.

However, **I would not cite this paper as strong evidence for large-scale parallel scalability**. It demonstrates that the framework _can execute its components in parallel_, but its central contribution is not a strong-scaling study or demonstration of billion-element topology optimization. That distinction matters for your CalTop literature review.

### Numerical demonstrations

The framework is demonstrated for **2D, axisymmetric, and 3D domains**, including both laminar and turbulent flows using the Spalart–Allmaras turbulence model. The topology variable is nodal, the objective is energy dissipation, OpenFOAM supplies the finite-volume primal solution, and IPOPT drives the optimization.

For example, their classical 2D double-pipe verification uses a mesh containing **30,251 nodes and 60,000 elements** and recovers the topology of Borrvall and Petersson.

They also verify their adjoint sensitivities against finite differences, which is particularly important because their approach involves transferring the primal solution between two discretization environments.

### What is useful for your CalTop paper

I think this paper is useful for a **different part of your argument** than the large-scale PETSc/parallel topology-optimization papers.

The latter support:

Fine discretization→large FE systems→computational bottleneck→need for parallel solvers\boxed{\text{Fine discretization} \rightarrow \text{large FE systems} \rightarrow \text{computational bottleneck} \rightarrow \text{need for parallel solvers}}

Alonso et al. instead supports:

Complex multiphysics topology optimization→complex sensitivity analysis→need for modular computational frameworks\boxed{\text{Complex multiphysics topology optimization} \rightarrow \text{complex sensitivity analysis} \rightarrow \text{need for modular computational frameworks}}

This connects nicely to **CalTop + CalculiX + SU2 + preCICE + FADO/IPOPT**. Alonso et al. explicitly argue that their framework combines the capabilities of established open-source solvers rather than requiring a completely new monolithic topology-optimization code.

For your manuscript, I would therefore use this reference when transitioning from the **computational-cost problem** into the **software/framework problem**. A sentence along these lines would fit well:

> Beyond the computational demands associated with increasingly fine discretizations, extending topology optimization to complex physical models introduces additional challenges in solver integration and sensitivity analysis. Modular approaches have therefore emerged in which established simulation, adjoint, and optimization environments are coupled within a common framework; for example, Alonso _et al._ combined OpenFOAM for finite-volume flow solutions with FEniCS/dolfin-adjoint for high-level discrete-adjoint sensitivity analysis and IPOPT for topology optimization.

That sets up CalTop very naturally, while avoiding claiming that this particular paper demonstrates large-scale HPC scalability.