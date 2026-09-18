

**Tae Soo Kim, Jae Eun Kim, and Yoon Young Kim (2004)**  
_International Journal of Solids and Structures_, **41**, 2623–2641. DOI: 10.1016/j.ijsolstr.2003.11.027.

This paper develops a **parallel density-based topology optimization framework for structural eigenvalue problems**. Unlike approaches that parallelize only the finite-element solve, the authors parallelize essentially the **entire topology-optimization process**: finite-element assembly/solution, eigenvalue analysis, sensitivity calculations, and the optimality-criteria design update. The central computational strategy is **physical domain decomposition with MPI**, combined with **preconditioned conjugate gradient (PCG)** linear solves, a **parallel subspace iteration eigensolver**, and a particularly interesting **successive-estimation strategy** that reuses solutions from previous iterations as initial guesses.

For your CalTop work, the most interesting part is arguably not the eigenvalue objective itself. It is the idea that **successive topology-optimization iterations generate very similar linear systems**, and therefore throwing away the previous displacement/solution vector and starting every iterative solve from zero wastes information.

---

# 1. Why parallelize the entire topology-optimization problem?

The authors begin with the observation that topology optimization generally requires **tens to hundreds of design iterations**. Therefore, even if one structural analysis is manageable, repeatedly solving large systems can make the complete optimization prohibitively expensive.

They distinguish two broad approaches to parallelization:

Parallelization→{loop/array partitioning,physical domain decomposition.\text{Parallelization} \rightarrow \begin{cases} \text{loop/array partitioning},\\ \text{physical domain decomposition}. \end{cases}

They choose **domain decomposition**.

Their important conceptual step is to decompose not only the FE problem but also the optimization variables. Each processor owns a physical portion of the structure and therefore carries out much of the analysis, sensitivity calculation, and density update locally.

The paper's architecture can therefore be thought of as

Domain decomposition→{parallel FE solveparallel eigensolveparallel sensitivitiesparallel OC update.\boxed{ \text{Domain decomposition} \rightarrow \begin{cases} \text{parallel FE solve}\\ \text{parallel eigensolve}\\ \text{parallel sensitivities}\\ \text{parallel OC update}. \end{cases}}

This differs from a framework in which the FEA is distributed but all sensitivities and optimization operations are gathered onto one processor.

---

# 2. Domain decomposition of the structural problem

Consider the standard equilibrium equation

Ku=F.\mathbf K\mathbf u=\mathbf F.

The physical domain is divided into NdN_d subdomains. The authors express the global matrices as sums of subdomain contributions,

K=∑s=1NdKs,\mathbf K = \sum_{s=1}^{N_d}\mathbf K_s,

and

F=∑s=1NdFs.\mathbf F = \sum_{s=1}^{N_d}\mathbf F_s.

The element-level stiffness assembly remains

K=∑e=1Neke=∑e=1Ne∫ΩeBeTCeBe dΩ.\mathbf K = \sum_{e=1}^{N_e}\mathbf k_e = \sum_{e=1}^{N_e} \int_{\Omega_e} \mathbf B_e^T \mathbf C_e \mathbf B_e \,d\Omega.

The key point is that Ks\mathbf K_s and Fs\mathbf F_s can be assembled independently within each subdomain.

The paper's Fig. 1 illustrates this nicely: instead of thinking of one global mesh handled by every processor, each processor effectively works on a piece of the physical structure.

---

# 3. Parallel PCG linear solver

For solving

Ku=F,\mathbf K\mathbf u=\mathbf F,

the authors use a **Preconditioned Conjugate Gradient (PCG)** method.

They point out that CG is attractive for parallel finite-element analysis because its dominant operations are matrix-vector and vector-vector products, which can be distributed naturally across subdomains.

The preconditioner used in the paper is relatively simple:

Jacobi preconditioning.\boxed{\text{Jacobi preconditioning}.}

The inverse preconditioning operator is itself decomposed,

D−1=∑s=1NdDs−1.\mathbf D^{-1} = \sum_{s=1}^{N_d}\mathbf D_s^{-1}.

So the structural solver is essentially

MPI domain decomposition+PCG+Jacobi preconditioner.\boxed{ \text{MPI domain decomposition} + \text{PCG} + \text{Jacobi preconditioner}. }

This is considerably simpler than the multigrid/AMG strategy in the Aage et al. paper you just had me summarize.

---

# 4. The successive-estimation idea

This is one of the most useful ideas in the paper for CalTop.

Ordinarily, an iterative linear solve might begin with

u(0)=0.\mathbf u^{(0)}=\mathbf 0.

But during topology optimization,

ρ(k)→ρ(k+1)\rho^{(k)} \rightarrow \rho^{(k+1)}

usually changes gradually, particularly as the optimization converges.

Consequently,

K(ρ(k))≈K(ρ(k+1)).\mathbf K(\rho^{(k)}) \approx \mathbf K(\rho^{(k+1)}).

The authors therefore propose using the solution from the previous design iteration as the initial guess for the new solve:

u0(k+1)=u(k).\boxed{ \mathbf u_0^{(k+1)} = \mathbf u^{(k)}. }

They call this **successive estimation**.

Their reasoning is straightforward: as topology optimization converges, the structure changes less and less between optimization iterations. Therefore, the previous structural solution becomes an increasingly good approximation to the next solution. They report that this substantially reduces the number of PCG iterations later in the optimization.

This is essentially a **warm start for the linear solver**.

For CalTop, this concept becomes particularly interesting if you replace PARDISO with PETSc/KSP: instead of resetting

U0=0\mathbf U_0=0

for every design evaluation, you could preserve the previous converged U\mathbf U and provide it as the initial KSP solution vector.

---

# 5. Communication requirements

The authors identify two types of MPI communication.

The first is communication between neighboring subdomains along their common interfaces. They call this

Commbnd.\boxed{\mathrm{Comm}_{bnd}}.

For example, if multiple processors contribute quantities to a node located on a subdomain boundary, those contributions must be accumulated to produce the correct global nodal quantity.

The second is a global summation operation,

Commsum,\boxed{\mathrm{Comm}_{sum}},

used for quantities such as dot products, norms, global mass, etc.

The paper implements both using **MPI**.

This distinction is important because PCG repeatedly requires both operations. Consequently, communication eventually limits strong scaling.

Schematically,

PCG iteration=local computation⏟parallel+boundary exchange⏟Commbnd+global reductions⏟Commsum.\text{PCG iteration} = \underbrace{\text{local computation}}_{\text{parallel}} + \underbrace{\text{boundary exchange}}_{\mathrm{Comm}_{bnd}} + \underbrace{\text{global reductions}}_{\mathrm{Comm}_{sum}}.

---

# 6. Eigenvalue problem

The primary problem considered by the paper is

Kxj=λjMxj,j=1,…,p.\mathbf K\mathbf x_j = \lambda_j\mathbf M\mathbf x_j, \qquad j=1,\ldots,p.

The goal is to obtain several of the lowest structural eigenvalues/eigenvectors.

Rather than using a direct eigensolver, they use **subspace iteration**.

At each subspace iteration,

KP(i+1)=MX(i),\mathbf K\mathbf P^{(i+1)} = \mathbf M\mathbf X^{(i)},

followed by projection,

K(i+1)=P(i+1)TKP(i+1),\mathbf K^{(i+1)} = \mathbf P^{(i+1)T} \mathbf K \mathbf P^{(i+1)}, M(i+1)=P(i+1)TMP(i+1).\mathbf M^{(i+1)} = \mathbf P^{(i+1)T} \mathbf M \mathbf P^{(i+1)}.

The expensive operation is therefore solving

KP=MX,\mathbf K\mathbf P=\mathbf M\mathbf X,

which has **multiple right-hand sides**.

---

# 7. Parallel subspace iteration

Each column of P\mathbf P requires solving a structural linear system. These solves are performed using the same parallel PCG framework.

Thus their eigenvalue solver looks approximately like

Subspace iteration→multiple Kx=b→parallel PCG.\boxed{ \text{Subspace iteration} \rightarrow \text{multiple } \mathbf Kx=\mathbf b \rightarrow \text{parallel PCG}. }

The authors explicitly acknowledge that this is a weakness relative to a direct solver: once a direct solver has factorized K\mathbf K, it can handle multiple right-hand sides efficiently.

They state that Gaussian-elimination-based direct solvers are generally efficient for multiple RHS problems, but argue that these methods are not efficiently parallelized within their particular domain-decomposition framework.

This makes the successive-estimation strategy especially important.

---

# 8. Successive estimation becomes even more important for eigenproblems

They extend the warm-start concept to the eigenvalue problem.

Instead of repeatedly beginning each PCG solve from scratch during subspace iteration, previous approximations to the eigenvectors/projection matrices are reused.

The effect is substantial.

For the seven-mode test problem, without successive estimation the total number of PCG iterations is

45,760\boxed{45,760}

and the elapsed time is

102 s.\boxed{102\text{ s}}.

With successive estimation,

19,739 PCG iterations\boxed{19,739\text{ PCG iterations}}

and

58 s.\boxed{58\text{ s}}.

That corresponds to approximately a **57% reduction in PCG iterations** and a **43% reduction in elapsed time**.

The tables also show something interesting: once individual eigenvectors become nearly converged, their PCG solves can require only **two iterations** under the successive-estimation scheme.

---

# 9. Topology-optimization formulation

The paper uses the density method.

The design variable is the element relative density

ρe.\rho_e.

The objective is to maximize several eigenvalues subject to a mass constraint.

The authors express the minimization objective as

f(ρ)=−ln⁡(λ1w1λ2w2⋯λNkwNk).f(\boldsymbol{\rho}) = -\ln \left( \lambda_1^{w_1} \lambda_2^{w_2} \cdots \lambda_{N_k}^{w_{N_k}} \right).

Equivalently,

f=−∑j=1Nkwjln⁡λj.f = -\sum_{j=1}^{N_k} w_j\ln\lambda_j.

The mass constraint is

h(ρ)=∑e=1NeρeVe−M0≤0,h(\boldsymbol{\rho}) = \sum_{e=1}^{N_e} \rho_e V_e-M_0 \leq0,

with

ϵ≤ρe≤1.\epsilon\leq\rho_e\leq1.

Using the logarithm is useful because it balances contributions from eigenvalues of different magnitudes.

---

# 10. SIMP interpolation

The material stiffness is penalized according to

Ce(ρe)=ρenC0\boxed{ \mathbf C_e(\rho_e) = \rho_e^n\mathbf C_0 }

where nn is the SIMP penalty parameter.

The authors state that

n=2−3\boxed{n=2-3}

is typically used.

The eigenvalue sensitivity is

∂λj∂ρe=1ρe[nxjTkexj−λjxjTmexj],\frac{\partial\lambda_j}{\partial\rho_e} = \frac{1}{\rho_e} \left[ n\mathbf x_j^T\mathbf k_e\mathbf x_j - \lambda_j\mathbf x_j^T\mathbf m_e\mathbf x_j \right],

while

∂h∂ρe=Ve.\frac{\partial h}{\partial\rho_e} = V_e.

Notice the appearance of **both stiffness and mass contributions** in the eigenvalue sensitivity. This is fundamentally different from compliance sensitivity because changing density changes both

K(ρ)andM(ρ).\mathbf K(\rho) \quad\text{and}\quad \mathbf M(\rho).

---

# 11. Parallel Optimality Criteria update

The optimizer is an **Optimality Criteria (OC)** method rather than MMA or IPOPT.

The Lagrangian is

L(ρ,λ)=f(ρ)+λh(ρ).L(\rho,\lambda) = f(\rho)+\lambda h(\rho).

The resulting density update has the familiar multiplicative OC form

ρe(i+1)=Peηρe(i),\rho_e^{(i+1)} = P_e^\eta\rho_e^{(i)},

where PeP_e depends on the ratio of objective and mass sensitivities.

The important parallel observation is that

∂f∂ρeand∂h∂ρe\frac{\partial f}{\partial\rho_e} \quad\text{and}\quad \frac{\partial h}{\partial\rho_e}

are **element-local quantities**.

Therefore each processor can independently update the densities belonging to its own subdomain.

Only global quantities such as total mass require MPI reductions.

Consequently, their optimization step has much lower communication overhead than the PCG solve:

FE solve: Commbnd+Commsum\boxed{ \text{FE solve: } \mathrm{Comm}_{bnd}+\mathrm{Comm}_{sum} }

versus

OC update: Commsum only.\boxed{ \text{OC update: } \mathrm{Comm}_{sum}\text{ only}. }

The authors explicitly conclude that the OC algorithm therefore parallelizes more efficiently than PCG.

---

# 12. Scaling behavior

The paper does **not** claim ideal scaling.

As the number of subdomains increases, the number of nodes shared between processors increases. Therefore communication becomes increasingly important relative to computation.

The authors define parallel efficiency as

E(P)=TseqP T(P).E(P) = \frac{T_{\mathrm{seq}}} {P\,T(P)}.

They observe that parallel efficiency decreases as the processor count increases and explicitly connect this to **Amdahl's law**.

The plot on page 9 illustrates the effect clearly: elapsed time falls sharply as the number of processors initially increases, but the benefit progressively flattens while parallel efficiency drops.

This is directly relevant to strong-scaling studies: eventually,

Tcommunication∼Tcomputation\boxed{ T_{\mathrm{communication}} \sim T_{\mathrm{computation}} }

and adding more CPUs provides diminishing returns.

---

# 13. Numerical example 1 — cantilever reinforcement

The first topology-optimization test maximizes a combination of the **lowest four eigenvalues**, with equal weighting and a **30% mass constraint**.

Two meshes are considered:

160×32160\times32

and

320×64.320\times64.

A checkerboard-control filter is applied.

The optimized structures shown on page 13 develop truss-like reinforcement patterns.

The eigenfrequency improvements are substantial:

|Mode|Initial|160×32160\times32|320×64320\times64|
|---|--:|--:|--:|
|1|3.46 Hz|4.37 Hz (+26.3%)|4.40 Hz (+27.2%)|
|2|12.88 Hz|17.78 Hz (+38.0%)|19.35 Hz (+50.2%)|
|3|21.88 Hz|28.28 Hz (+29.3%)|29.65 Hz (+35.5%)|
|4|26.01 Hz|34.98 Hz (+34.5%)|43.20 Hz (+66.1%)|

The scaling plot on page 14 again shows decreasing elapsed time but decreasing parallel efficiency as the processor count rises. More importantly, Fig. 8 shows the dramatic reduction in cumulative computational cost obtained by successive estimation.

---

# 14. Numerical example 2 — 3-D elbow

The second example is more computationally demanding.

The three-dimensional cantilever elbow contains

64,000 elements\boxed{64,000\text{ elements}}

and

213,003 DOFs.\boxed{213,003\text{ DOFs}}.

It is decomposed into

36 subdomains\boxed{36\text{ subdomains}}

and solved on **36 CPUs**.

The optimization maximizes the lowest two eigenvalues with a **15% mass constraint**.

The first eigenfrequency increases from

1.06→5.39 Hz,1.06\rightarrow5.39\text{ Hz},

while the second increases from

1.23→8.65 Hz.1.23\rightarrow8.65\text{ Hz}.

The optimization takes **76 design iterations**.

The page-15 figure is useful because it shows the decomposition and optimized structure together: the decomposition is purely computational and does not restrict the topology to individual subdomains.

---

# 15. Practical example — optical pickup bobbin

The final example is an industrial optical pickup actuator.

The mesh contains

135,807 elements\boxed{135,807\text{ elements}}

and

407,421 DOFs,\boxed{407,421\text{ DOFs}},

distributed across **12 subdomains**.

The density variables are linked in the zz-direction to impose a manufacturability condition.

The result is particularly interesting because the optimization simultaneously produces a lighter and dynamically stiffer design:

m:752→636 mg,m: 752\rightarrow636\text{ mg},

while

f1:27.8→29.1 kHz.f_1: 27.8\rightarrow29.1\text{ kHz}.

Only **44 optimization iterations** are required.

The photographs and optimized geometry on page 16 show that this is intended as a practical engineering demonstration rather than simply a canonical benchmark.

---

# 16. What is computationally important about this paper?

The paper's computational workflow can be summarized as

Domain decomposition↓Local FE assembly↓Parallel PCG↓Parallel subspace iteration↓Eigenvalue sensitivities↓Local OC density updates↓MPI global reductions↓ρk+1\boxed{ \begin{array}{c} \text{Domain decomposition}\\ \downarrow\\ \text{Local FE assembly}\\ \downarrow\\ \text{Parallel PCG}\\ \downarrow\\ \text{Parallel subspace iteration}\\ \downarrow\\ \text{Eigenvalue sensitivities}\\ \downarrow\\ \text{Local OC density updates}\\ \downarrow\\ \text{MPI global reductions}\\ \downarrow\\ \rho^{k+1} \end{array}}

with **successive estimation spanning both the analysis and optimization loops**. The paper's Fig. 5 explicitly depicts this reuse strategy.

That is really the paper's central idea: topology optimization contains significant _temporal coherence_. The solution at optimization iteration kk contains useful information for iteration k+1k+1.

---

# Comparison with the Aage et al. paper

There is an interesting progression between this 2004 paper and the 2017 Aage et al. paper you just asked about.

||**Kim et al. (2004)**|**Aage et al. (2017)**|
|---|---|---|
|Main problem|Eigenvalue TO|Compliance TO|
|Parallelism|MPI domain decomposition|Massively distributed|
|Linear solver|PCG|FGMRES|
|Preconditioner|Jacobi|Multilevel MG/AMG|
|Eigen solver|Subspace iteration|—|
|Optimization|OC|OC|
|Key acceleration|Successive estimation|Multigrid hierarchy|
|Largest reported mesh|135,807 elements*|∼1.1\sim1.1 billion|
|Main HPC issue|Parallelizing complete TO|Extreme-scale linear solve|

(_The elbow uses 64,000 elements; the bobbin example uses 135,807._)

The huge difference in achievable scale is instructive. Kim et al. already recognized that **iterative solvers and domain decomposition were necessary for scalable TO**, but their Jacobi-PCG preconditioning is relatively weak. Aage et al. later demonstrated what is needed to push the same general philosophy to billions of elements: sophisticated multilevel preconditioning.

---

# Most relevant lesson for CalTop

For your current CalTop architecture, I would separate the lessons from this paper into **three levels**.

First, the authors support the general direction of moving away from a monolithic direct solve toward

distributed FE assembly + iterative Krylov solver.\boxed{\text{distributed FE assembly + iterative Krylov solver}.}

Second, if you move your

K(ρ)U=F\mathbf K(\rho)\mathbf U=\mathbf F

solve from PARDISO to PETSc, the paper strongly suggests **not starting KSP from zero at every IPOPT design evaluation**. Because consecutive density fields are usually similar,

ρk+1≈ρk,\rho^{k+1}\approx\rho^k,

you should test

U0k+1=Uk.\boxed{\mathbf U_0^{k+1}=\mathbf U^k.}

The paper provides direct evidence that this kind of reuse can substantially reduce iterative-solver work.

Third, the paper also tells you where a simple implementation will eventually run into trouble. **Jacobi-PCG is easy to parallelize, but it is not necessarily a sufficiently powerful preconditioner for very large SIMP topology-optimization systems.** The later Aage result therefore gives the natural evolution:

Kim et al.PCG + Jacobi + warm start\text{Kim et al.} \quad \boxed{\text{PCG + Jacobi + warm start}} ↓\downarrow Aage et al.Krylov + multigrid/AMG + distributed memory.\text{Aage et al.} \quad \boxed{\text{Krylov + multigrid/AMG + distributed memory}}.

For CalTop, a particularly interesting intermediate path would therefore be something like

PETSc KSP+previous-iteration solution as initial guess+hypre/BoomerAMG preconditioning\boxed{ \text{PETSc KSP} + \text{previous-iteration solution as initial guess} + \text{hypre/BoomerAMG preconditioning} }

rather than attempting to reproduce the older Jacobi-PCG implementation literally.

The authors themselves conclude that the main achievements are the parallel OC update with minimal inter-subdomain communication, the parallel PCG-based subspace iteration, and the successive-estimation strategy; together these allow topology-optimization problems that were otherwise impractical on a small number of CPUs.