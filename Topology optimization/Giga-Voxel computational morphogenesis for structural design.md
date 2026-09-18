

**Niels Aage, Erik Andreassen, Boyan S. Lazarov, and Ole Sigmund (2017)**  
_Nature_, **550**, 84–86. DOI: 10.1038/nature23911.

This paper demonstrates **density-based topology optimization at unprecedented scale**, solving a full-scale aircraft-wing structural design problem with approximately **1.1 billion design variables/elements**. The main contribution is not a new topology-optimization formulation, but the computational framework that makes giga-voxel optimization possible on thousands of CPUs. The authors argue that insufficient spatial resolution—not necessarily inadequate optimization physics—is one of the major reasons previous full-wing topology optimization studies failed to recover detailed structural features such as ribs and spars.

## Density-based topology optimization

The authors explicitly use the **density approach** to topology optimization, building on the classical work in **[1,2]**. The structural physics are static linear elasticity, discretized using **8-node hexahedral finite elements**:

K(ρ)u=F.\mathbf K(\boldsymbol{\rho})\mathbf u=\mathbf F.

A single density variable is assigned to each design element. Material properties are interpolated using SIMP,

E(ρ)=Ev+ρp(Esolid−Ev),E(\rho) = E_v+ \rho^p(E_{\mathrm{solid}}-E_v),

where

0≤ρ≤1.0\leq\rho\leq1.

The solid material is aluminum with

Esolid=70 GPa,E_{\mathrm{solid}}=70\text{ GPa},

while the void stiffness is

Ev=10−9Esolid.E_v=10^{-9}E_{\mathrm{solid}}.

Intermediate densities are penalized through the exponent pp to obtain approximately 0–1 final designs.

The optimization objective is **minimum compliance**, equivalently maximum stiffness. For multiple loading conditions, the objective is the sum of the individual compliances,

min⁡xϕ=∑i=1LFiTui,\min_{\mathbf x} \quad \phi=\sum_{i=1}^{L}\mathbf F_i^T\mathbf u_i,

subject to

K(x)ui=Fi,\mathbf K(\mathbf x)\mathbf u_i=\mathbf F_i,

a volume constraint

V(x)V∗−1≤0,\frac{V(\mathbf x)}{V^*}-1\leq0,

and

0≤xj≤1.0\leq x_j\leq1.

Thus, this is a conventional **density-based, volume-constrained compliance minimization problem**, scaled to an extraordinary number of design variables.

## Density filtering and sensitivities

A density filter is applied because of the usual numerical stability and mesh-dependence problems associated with density-based topology optimization. The filter follows **[20,21]** and maps the mathematical design variables xix_i to physical densities ρe\rho_e using a weighted neighborhood operation with prescribed filter radius RR.

The objective sensitivities are evaluated using the **adjoint method [22]**, and the density-filter contribution is included through the chain rule. The overall problem is solved using a **nested approach with an optimality-criteria algorithm**, following the standard methodology in **[2,23]**.

So the basic optimization loop is essentially

ρ→K(ρ)→u→C→dCdρ→filter→OC update.\boxed{ \rho \rightarrow \mathbf K(\rho) \rightarrow \mathbf u \rightarrow C \rightarrow \frac{dC}{d\rho} \rightarrow \text{filter} \rightarrow \text{OC update}. }

## SIMP continuation

A particularly relevant detail is that the authors **do not use a fixed SIMP penalty throughout the optimization**.

They point out that p=1p=1 produces a convex optimization problem but results in substantial intermediate-density material. Starting immediately with something like p=3p=3, on the other hand, rapidly produces a 0–1 design but tends to lock the optimizer into structures with relatively crude geometric detail.

They therefore use a continuation strategy:

p:1→4\boxed{p:1\rightarrow4}

in increments of

Δp=0.25\Delta p=0.25

distributed over **400 design cycles**.

This continuation strategy is important to their giga-voxel result because the objective is not merely to obtain a black-and-white design, but to allow fine structural features to emerge before strong SIMP penalization forces the design toward 0–1 densities.

## Why giga-voxel resolution matters

The authors identify **spatial resolution** as one of the principal limitations of conventional large-scale topology optimization.

At the time, state-of-the-art implementations were typically limited to around a few million voxels. For a full-scale aircraft wing, this produces characteristic feature sizes around several centimeters, which the authors argue is insufficient to resolve detailed internal structures.

Previous aircraft-wing topology optimization studies **[9,13–15]** had produced relatively coarse structural layouts. In particular, Ref. **[15]** suggested that the absence of recognizable ribs and spars might arise from inappropriate physics, insufficient load cases, boundary conditions, or an incomplete optimization formulation.

Aage et al. propose another explanation:

the design resolution is simply too low.\boxed{\text{the design resolution is simply too low}.}

Their giga-voxel results provide evidence for this argument: once the resolution is increased dramatically, recognizable—and unconventional—rib, spar, truss, and wall structures emerge naturally from the density optimization.

## The NASA CRM wing problem

The main demonstration is based on the **NASA Common Research Model (CRM) [10,11]**, representing a transport aircraft similar in scale to a Boeing 777.

The half-wing has approximately

b/2=27 m,b/2=27\text{ m},

with root and tip chords of approximately 12 m and 1.5 m, respectively.

The wing is discretized using

1216×3456×2561216\times3456\times256

hexahedral elements, giving approximately

1.1 billion voxels.\boxed{1.1\text{ billion voxels}}.

The maximum element size near the root is approximately **0.8 cm**.

This means that the optimization has on the order of **one billion element-density design variables**.

## Loading conditions

The aerodynamic loads come from NASA CRM data **[10,11]**.

The authors consider aerodynamic conditions at

M∞=0.85M_\infty=0.85

and an altitude of

10,700 m.10{,}700\text{ m}.

Two aerodynamic loading conditions correspond to

α=0∘\alpha=0^\circ

and

α=4∘.\alpha=4^\circ.

The outermost voxel layer is kept permanently solid to represent the aerodynamic skin, while the optimizer is given essentially unrestricted freedom to distribute material inside the wing.

Extended Data Figure 2 also shows a third loading condition representing the engine load.

## Effect of multiple load cases

One of the paper's most interesting structural results concerns **multiple loading conditions**.

With only one aerodynamic load case, the optimizer tends to produce **open-walled wing-box structures**, which have poor torsional stiffness.

When two or more loading conditions are included, the optimizer instead produces **closed, torsionally stiff wing boxes**.

Extended Data Figure 3 compares:

(a)α=0∘,(b)α=4∘,(c)α=0∘+4∘,(d)α=0∘+4∘+engine load.\begin{array}{ll} (a)&\alpha=0^\circ,\\ (b)&\alpha=4^\circ,\\ (c)&\alpha=0^\circ+4^\circ,\\ (d)&\alpha=0^\circ+4^\circ+\text{engine load}. \end{array}

The topology changes substantially as additional loading conditions are introduced.

This is an important conclusion for aircraft topology optimization: **the topology is strongly dependent on the load-case set**, so a physically meaningful wing design requires multipoint loading.

## Emergent wing structure

Perhaps the most striking result is that the optimizer is **not told to create spars or ribs**.

Apart from the prescribed thin outer skin, there are no a priori assumptions about the internal structural arrangement. Nevertheless, after 400 optimization cycles, the design spontaneously develops curved spars, ribs, truss-like structures, and walls.

More interestingly, the resulting structure differs from a conventional straight-rib/straight-spar wing box.

The optimized spars become **curved**, increasing torsional stiffness, while many ribs become **curved and diagonally oriented** rather than remaining perpendicular to the spars.

The resulting internal structure resembles biological bone structures, particularly the internal reinforcement of a hornbill bird beak. The authors relate this analogy to Wolff's law **[16]**, since both biological adaptation and topology optimization distribute material in response to applied loads.

---

# CPU-based solution strategy

This is where the paper becomes especially relevant to your CalTop work.

For approximately one billion finite elements, the structural system contains **more than three billion unknowns**.

The authors state explicitly that, despite the sparsity of the stiffness matrix,

> such systems cannot practically be solved using direct solvers because of their storage and memory requirements.

Instead, scalable **iterative solvers with effective preconditioning** are required.

This is precisely the scaling issue you are encountering with PARDISO, only taken to a much larger extreme.

## PETSc

Their solver infrastructure is implemented as an extension to **PETSc [27]**, building on the parallel topology-optimization framework introduced in **[25]**.

The solver architecture is substantially more sophisticated than simply

CG + AMG.\text{CG + AMG}.

It is a **multilevel Krylov/multigrid method**.

## Four-level geometric multigrid

The authors first use **four geometric multigrid levels** to reduce the full problem.

The multigrid hierarchy uses **Galerkin projection**, with

Kl+1=RlKlPl.\mathbf K_{l+1} = \mathbf R_l \mathbf K_l \mathbf P_l.

The smoother consists of **Chebyshev iterations preconditioned by successive over-relaxation (SOR)**.

This geometric multigrid process continues until the coarse system contains approximately

6 million DOFs.\boxed{6\text{ million DOFs}}.

## AMG + CG on the coarse level

The remaining six-million-DOF coarse problem is itself still far too large for a conventional direct factorization.

Therefore, the authors solve the coarse problem using

Algebraic Multigrid-preconditioned Conjugate Gradient.\boxed{\text{Algebraic Multigrid-preconditioned Conjugate Gradient}}.

Thus the hierarchy is approximately

3×109 DOFs\boxed{ 3\times10^9\text{ DOFs} } ↓\downarrow Geometric Multigrid\text{Geometric Multigrid} ↓\downarrow 6×106 DOFs\boxed{ 6\times10^6\text{ DOFs} } ↓\downarrow AMG-preconditioned CG.\text{AMG-preconditioned CG}.

## Outer solver: FGMRES

The overall Krylov solver is **Flexible GMRES (FGMRES) [28]**.

The authors choose FGMRES because the multilevel preconditioner changes slightly between iterations as a consequence of the smoothing procedure.

So, more accurately, their solver architecture is

FGMRES+{4-level geometric multigrid+SOR-preconditioned Chebyshev smoothing+AMG-preconditioned CG coarse solve.\boxed{ \text{FGMRES} + \begin{cases} \text{4-level geometric multigrid}\\ \quad+\text{SOR-preconditioned Chebyshev smoothing}\\ \quad+\text{AMG-preconditioned CG coarse solve}. \end{cases} }

This is a very different philosophy from sparse direct factorization.

---

# CPU scale and computational cost

All giga-scale computations were performed on the **Curie supercomputer** in France.

The authors determined experimentally that approximately

8,000 CPU processors\boxed{8{,}000\text{ CPU processors}}

provided the appropriate balance between computational performance and memory requirements.

The complete optimization requires approximately

1−5 days on 8,000 CPUs.\boxed{1-5\text{ days on 8,000 CPUs}}.

This is for approximately **400 topology-optimization design cycles**.

The paper therefore demonstrates density-based topology optimization at approximately

1.1×109 elements\boxed{ 1.1\times10^9 \text{ elements} }

using

∼8,000 CPUs.\boxed{ \sim8,000\text{ CPUs}. }

---

# Why the linear solver is difficult

The paper identifies several reasons why the linear-elastic systems generated by topology optimization are particularly challenging.

First, SIMP creates extremely large stiffness contrasts between solid and void regions:

Ev=10−9Esolid.E_v=10^{-9}E_{\mathrm{solid}}.

Consequently,

κ(K)\kappa(\mathbf K)

can become very large.

Second, aircraft wings have **large geometric aspect ratios**.

Third, mapped hexahedral meshes may contain poorly shaped elements.

The authors explicitly warn that solver strategies that perform well on smaller topology-optimization problems can become inadequate when the same approach is scaled to billions of elements **[24]**.

This is one of the paper's most important computational messages:

parallelization alone does not guarantee scalability.\boxed{ \text{parallelization alone does not guarantee scalability}. }

You also need a solver whose **iteration count remains manageable as the mesh and stiffness contrast increase**.

---

# Weight-saving estimates

The authors estimate that the unconventional wing structures could provide approximately

2−5%\boxed{2-5\%}

structural mass reduction, corresponding to approximately

200−500 kg per wing.200-500\text{ kg per wing}.

They separately investigate why.

For the curved spars, an analytical study suggests that the rounded geometry increases torsional stiffness. For representative wing-box dimensions, the estimated torsional-stiffness improvement is approximately **4%**, while bending stiffness decreases by only about **0.5%**. The resulting practical benefit is estimated at roughly **1–4% stiffness improvement or equivalent weight saving**, depending on the balance between bending and torsional loading.

For the unconventional curved/diagonal ribs, they perform a separate FE comparison using **141 million elements and 430 million DOFs on 640 CPU cores**. At equal mass, the topology-inspired structure improves compliance by **0.92%** for one aerodynamic load case and **0.83%** for the second.

Combining these effects leads to their overall estimated **2–5% wing mass reduction**, or roughly **400–1,000 kg across both wings**, which they estimate could save **40–200 tons of fuel annually [29,30]**.

---

# Important limitations

The optimized CRM wing should **not** be interpreted as a production-ready aircraft structure.

The paper explicitly states that the model includes only

static linear elasticity.\boxed{\text{static linear elasticity}}.

It does **not** include:

- buckling,
    
- nonlinear structural response,
    
- dynamics,
    
- anisotropic/composite materials,
    
- or aeroelasticity.
    

These are explicitly identified as areas for future work.

This distinction is particularly important relative to your CalTop work: the aerodynamic pressures are prescribed load cases. The topology does **not** change the aerodynamic solution, and structural deformation does not feed back into the aerodynamic loads.

Thus this is **aerodynamically loaded topology optimization**, not aeroelastic topology optimization.

---

# Main conclusion

The central contribution of Aage et al. is demonstrating that **density-based topology optimization can be extended from component-scale problems involving millions of variables to full structural systems involving more than one billion variables**.

Their main argument is that resolution fundamentally affects the topology that the optimizer can discover. Coarse full-wing optimization can suppress physically meaningful structural features simply because the discretization cannot represent them. At giga-voxel resolution, curved spars, diagonal ribs, truss-like members, and multiscale reinforcement emerge without being prescribed beforehand.

From the CPU/HPC perspective, the paper demonstrates that such scale requires abandoning direct sparse factorization in favor of a carefully designed hierarchy:

PETSc→FGMRES→Geometric Multigrid→Chebyshev/SOR smoothing→AMG-PCG coarse solve.\boxed{ \text{PETSc} \rightarrow \text{FGMRES} \rightarrow \text{Geometric Multigrid} \rightarrow \text{Chebyshev/SOR smoothing} \rightarrow \text{AMG-PCG coarse solve}. }

The paper is therefore highly relevant to your current CalTop scaling discussion. Your PARDISO approach remains reasonable at your present problem size, but Aage et al. demonstrate what happens as density-based TO moves toward hundreds of millions or billions of DOFs: **memory requirements make direct factorization untenable, and the linear-elastic solve must be redesigned around distributed-memory iterative methods and multilevel preconditioning.**

The paper itself points toward further reductions in computational requirements through **model reduction [17,18]**, fewer optimization iterations, and deeper multilevel hierarchies **[19]**.