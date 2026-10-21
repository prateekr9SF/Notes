# Paper

## *Stress Constrained Topology Optimization*

**Authors:** Erik Holmberg, Bo Torstenfelt, and Anders Klarbring  
**Journal:** *Structural and Multidisciplinary Optimization*, Vol. 48, pp. 33–47, 2013  
**DOI:** 10.1007/s00158-012-0880-7

This paper develops a practical framework for **stress-constrained density-based topology optimization**. Its central idea is to avoid the two extremes of enforcing a stress constraint at every finite element or using only one global stress constraint. Instead, the authors introduce a **clustered stress formulation**, where stresses from multiple evaluation points are grouped and represented by a modified P-norm.

The paper is especially important for large-scale stress-constrained topology optimization because it addresses three major issues simultaneously:

1. the **stress singularity problem** as density approaches zero;
2. the enormous number of constraints produced by element-wise stress constraints; and
3. the loss of local stress information associated with a single global stress constraint.

The authors demonstrate the method on the **L-shaped beam** and **MBB beam** and show that including stress constraints during topology optimization can produce fundamentally different topologies from conventional compliance-based optimization—particularly designs that avoid geometrical stress singularities and severe stress concentrations.

---

# 1. Motivation

Traditional density-based topology optimization typically solves a problem such as

$$
\min_{\boldsymbol{\rho}} C(\boldsymbol{\rho})
$$

subject to a prescribed volume or mass.

This produces structures with efficient load paths and high stiffness, but it does **not guarantee acceptable stresses**. The authors point out that conventional compliance-optimized designs can contain severe stress concentrations and even geometrical features that cause stress singularities. Substantial manual redesign or subsequent shape optimization may therefore be required.

Their objective is therefore not necessarily to enforce the final engineering stress field perfectly during topology optimization. Rather, they want to prevent severe stress concentrations during the **conceptual design stage**, so that the resulting topology provides a much better starting point for subsequent detailed design.

This distinction is important:

$$
\boxed{
\text{The objective is not perfect local stress control, but stress-aware topology generation.}
}
$$

---

# 2. Basic Finite-Element Formulation

The design domain is discretized using finite elements, with one design variable associated with each designable element.

The raw design variables are collected in

$$
\mathbf{x}.
$$

A density filter transforms these into physical variables

$$
\boldsymbol{\rho}=\boldsymbol{\rho}(\mathbf{x}),
$$

which determine the stiffness and mass.

Structural equilibrium is

$$
\mathbf{K}(\boldsymbol{\rho}(\mathbf{x}))\mathbf{u}
=
\mathbf{F},
$$

so that

$$
\mathbf{u}(\mathbf{x})
=
\mathbf{K}^{-1}(\boldsymbol{\rho}(\mathbf{x}))\mathbf{F}.
$$

The authors use a **nested formulation**: equilibrium is solved inside the finite-element analysis rather than treated as an explicit optimization constraint.

---

# 3. Three Optimization Formulations

A particularly useful part of the paper is the comparison of **three different topology optimization formulations**.

## P1 — Minimum Mass with Stress Constraints

This is the primary formulation proposed by the authors:

$$
\min_{\mathbf{x}}
\sum_{e=1}^{n_e}m_e\rho_e(\mathbf{x})
$$

subject to

$$
\sigma_i^{PN}(\mathbf{x})
\leq
\bar{\sigma},
\qquad i=1,\ldots,n_c,
$$

and density bounds.

Here:

- $m_e$ = solid element mass,
- $n_e$ = number of design variables,
- $n_c$ = number of stress clusters,
- $\sigma_i^{PN}$ = aggregated P-norm stress for cluster $i$,
- $\bar{\sigma}$ = prescribed stress limit.

Thus, P1 asks:

> **What is the minimum amount of material required to satisfy the prescribed stress constraints?**

---

# 4. P2 — Minimum Compliance with Stress and Mass Constraints

The second formulation minimizes compliance:

$$
\min_{\mathbf{x}}
\frac{1}{2}\mathbf{F}^{T}\mathbf{u}
$$

subject to both

$$
\sigma_i^{PN}\leq\bar{\sigma}
$$

and

$$
\sum_{e=1}^{n_e}m_e\rho_e\leq M.
$$

This formulation is useful when the allowable structural mass is already known but both **stiffness and stress** matter.

---

# 5. P3 — Conventional Compliance-Based Topology Optimization

The third formulation is the conventional topology optimization problem:

$$
\min_{\mathbf{x}}
\frac{1}{2}\mathbf{F}^{T}\mathbf{u}
$$

subject only to

$$
\sum_{e=1}^{n_e}m_e\rho_e\leq M.
$$

There are **no stress constraints**.

The authors use P3 primarily as a baseline for determining how much topology changes when stress is explicitly considered.

---

# 6. Density Filtering

The authors use a design-variable filter to prevent checkerboarding and mesh dependency and to impose a minimum structural length scale.

The filtered density is

$$
\rho_e(\mathbf{x})
=
\frac{
\displaystyle\sum_{j\in\Omega_e}w_jx_j
}{
\displaystyle\sum_{j\in\Omega_e}w_j
},
$$

where the weights decrease linearly with distance:

$$
w_j=
\frac{r_0-r_j}{r_0}.
$$

Here $r_0$ is the filter radius.

The important distinction is that

$$
\boxed{\mathbf{x}=\text{optimization variables}}
$$

while

$$
\boxed{\boldsymbol{\rho}=\text{filtered physical variables}.}
$$

The filtered densities determine both structural stiffness and mass.

---

# 7. SIMP Stiffness Penalization

The global stiffness matrix is assembled as

$$
\mathbf{K}(\boldsymbol{\rho})
=
\sum_{e=1}^{n_e}
\eta_K(\rho_e)\hat{\mathbf{K}}_e,
$$

with

$$
\eta_K(\rho_e)=\rho_e^q.
$$

The authors use

$$
\boxed{q=3}.
$$

This is the standard SIMP mechanism used to discourage intermediate densities and drive the topology toward a black-and-white solution.

---

# 8. Stress Penalization and the Singularity Problem

This is one of the most important parts of the paper.

The solid-material stress at evaluation point $a$ is

$$
\hat{\boldsymbol{\sigma}}_a
=
\mathbf{E}\mathbf{B}_a\mathbf{u}.
$$

Instead of directly using this stress in the constraint, the authors introduce a density-dependent stress penalization:

$$
\boldsymbol{\sigma}_a
=
\eta_S(\rho_e)\hat{\boldsymbol{\sigma}}_a,
$$

with

$$
\boxed{
\eta_S(\rho_e)=\rho_e^{1/2}.
}
$$

This formulation is based on Bruggi's stress-relaxation approach.

Importantly,

$$
\lim_{\rho_e\rightarrow0}
\boldsymbol{\sigma}_a=0.
$$

Therefore, as an element becomes void, its penalized stress also disappears. This prevents the classical **stress singularity problem**, in which a low-density element retains a finite stress and consequently cannot be removed by the optimizer.

This differs conceptually from the $\epsilon$-relaxation used by Duysinx and Sigmund:

$$
\boxed{
\text{Duysinx/Sigmund: }\epsilon\text{-relaxation}
}
$$

versus

$$
\boxed{
\text{Holmberg et al.: density-dependent stress penalization}.
}
$$

---

# 9. Von Mises Stress

The penalized stress components are converted into von Mises stress:

$$
\sigma_a^{vM}
=
\left[
\sigma_{ax}^2+\sigma_{ay}^2+\sigma_{az}^2
-\sigma_{ax}\sigma_{ay}
-\sigma_{ay}\sigma_{az}
-\sigma_{az}\sigma_{ax}
+
3\tau_{axy}^2+
3\tau_{ayz}^2+
3\tau_{azx}^2
\right]^{1/2}.
$$

These element-level von Mises stresses are then used to construct the clustered stress constraints.

---

# 10. Why Stress Clustering?

The authors discuss three possible approaches:

### Local stress constraints

One constraint per stress evaluation point:

$$
\sigma_a^{vM}\leq\bar{\sigma}.
$$

This provides strong local control but becomes prohibitively expensive when the mesh contains many elements.

### Global stress constraint

All stresses are aggregated into one constraint.

This is computationally inexpensive but provides poor local stress control.

### Clustered stress constraints

The authors propose an intermediate approach:

$$
\boxed{
1<n_c\ll n_e.
}
$$

Each cluster contains multiple stress evaluation points, and one aggregated constraint is imposed per cluster.

The authors characterize the local formulation as too expensive and the global formulation as too rough, motivating clustering as a compromise between computational cost and local stress control.

---

# 11. Modified P-Norm Stress Aggregation

For cluster $i$, containing $N_i$ stress evaluation points, the authors define

$$
\boxed{
\sigma_i^{PN}
=
\left[
\frac{1}{N_i}
\sum_{a\in\Omega_i}
\left(\sigma_a^{vM}\right)^p
\right]^{1/p}.
}
$$

This differs from a conventional P-norm because of the normalization

$$
\frac{1}{N_i}.
$$

If all stresses in a cluster are identical,

$$
\sigma_a^{vM}=\sigma^{vM},
$$

then

$$
\sigma_i^{PN}=\sigma^{vM}.
$$

Thus, the aggregated constraint exactly represents the individual stresses when the cluster contains points having similar stress levels.

---

# 12. An Important Property: The Modified P-Norm Underestimates the Maximum

Because of the $1/N_i$ normalization,

$$
\left[
\frac{1}{N_i}
\sum_a
(\sigma_a^{vM})^p
\right]^{1/p}
\leq
\max_a\sigma_a^{vM}.
$$

Therefore,

$$
\boxed{
\sigma_i^{PN}
\leq
\sigma_{\max,i}.
}
$$

This is very important.

Satisfying

$$
\sigma_i^{PN}\leq\bar{\sigma}
$$

does **not necessarily imply**

$$
\sigma_a^{vM}\leq\bar{\sigma}
\qquad\forall a.
$$

Some local stresses may exceed the prescribed limit. The authors deliberately accept this because their goal is conceptual topology design and avoidance of severe stress concentrations rather than exact pointwise stress enforcement.

---

# 13. Why Divide by $N_i$?

The $1/N_i$ factor has an important numerical advantage.

The authors explain that it effectively provides **built-in scaling** of the constraint, which improves convergence—particularly during early optimization iterations when the initial topology may contain severe geometric stress concentrations.

The tradeoff is that local stresses can exceed the nominal constraint.

Their philosophy is essentially:

$$
\boxed{
\text{allow manageable local peaks}
\quad
\text{but eliminate topology-induced stress singularities}.
}
$$

---

# 14. Effect of the P-Norm Exponent

As expected,

$$
\lim_{p\rightarrow\infty}
\left[
\frac{1}{N_i}
\sum_a
(\sigma_a^{vM})^p
\right]^{1/p}
=
\max_a\sigma_a^{vM}.
$$

Therefore,

$$
p\uparrow
\quad\Rightarrow\quad
\sigma_i^{PN}\rightarrow\sigma_{\max,i}.
$$

At the other extreme,

$$
p=1
$$

produces the mean stress within the cluster.

However, the authors warn that excessively high $p$ causes numerical difficulties. Based on previous literature and their own numerical tests, they choose

$$
\boxed{p=8}
$$

for their numerical examples.

They also recommend normalizing stresses by the allowable stress to avoid numerical overflow:

$$
\boxed{
\left[
\frac{1}{N_i}
\sum_{a\in\Omega_i}
\left(
\frac{\sigma_a^{vM}}
{\bar{\sigma}}
\right)^p
\right]^{1/p}
\leq1.
}
$$

This is mathematically equivalent but numerically better scaled.

---

# 15. Two Clustering Strategies

The paper investigates two different ways of assigning stress evaluation points to clusters.

## A. Stress-Level Clustering

All element stresses are sorted from largest to smallest:

$$
\sigma_1\geq\sigma_2\geq\cdots\geq\sigma_{n_e}.
$$

Elements with similar stress values are grouped together.

For example:

$$
\underbrace{
\sigma_1,\sigma_2,\ldots
}_{\text{Cluster 1}}
\quad
\underbrace{
\sigma_k,\sigma_{k+1},\ldots
}_{\text{Cluster 2}}
\quad\cdots
$$

The major advantage is that stresses within each cluster are similar.

Therefore,

$$
\sigma_a\approx\sigma_b
\qquad
a,b\in\Omega_i,
$$

which makes the modified P-norm a much better approximation to the individual local stresses.

Low-stress clusters may eventually become inactive.

---

# 16. Distributed-Stress Clustering

The second strategy deliberately distributes high- and low-stress elements across the clusters.

After sorting,

- highest stress → cluster 1,
- second highest → cluster 2,
- ...
- then cycle back to cluster 1.

Each cluster therefore spans approximately the entire stress range.

The motivation is convergence: large local stresses are diluted by lower stresses within the same aggregate.

Consequently, the clustered stress measures tend to be similar across clusters.

The disadvantage is weaker local stress control.

---

# 17. Reclustering During Optimization

The stress distribution changes substantially as the topology evolves.

Therefore, the authors investigate periodically **recomputing the clusters**.

Conceptually:

$$
\text{FEA}
\rightarrow
\{\sigma_e\}
\rightarrow
\text{sort stresses}
\rightarrow
\text{rebuild clusters}
\rightarrow
\text{P-norm constraints}
\rightarrow
\text{optimization update}.
$$

An interesting complication is that reclustering technically changes the optimization problem between iterations.

Since the authors use MMA, which uses information from previous iterations to determine move limits, one might expect this changing constraint definition to create convergence problems. In practice, however, they report convergence to feasible designs without significant problems.

---

# 18. Sensitivity Analysis

Because MMA requires first-order derivatives, the paper derives the complete sensitivity analysis for the clustered stress constraints.

For

$$
\sigma_i^{PN}
=
\left[
\frac{1}{N_i}
\sum_a
(\sigma_a^{vM})^p
\right]^{1/p},
$$

the derivative follows from the chain rule:

$$
\frac{\partial\sigma_i^{PN}}{\partial x_b}
=
\sum_{a\in\Omega_i}
\frac{\partial\sigma_i^{PN}}
{\partial\sigma_a^{vM}}
\left(
\frac{\partial\sigma_a^{vM}}
{\partial\boldsymbol{\sigma}_a}
\right)^T
\frac{\partial\boldsymbol{\sigma}_a}
{\partial x_b}.
$$

Thus the sensitivity propagates through

$$
\boxed{
x_b
\rightarrow
\rho
\rightarrow
\mathbf K
\rightarrow
\mathbf u
\rightarrow
\boldsymbol{\sigma}
\rightarrow
\sigma^{vM}
\rightarrow
\sigma^{PN}.
}
$$

---

# 19. Why the Adjoint Method Is Used

Direct differentiation of displacement gives

$$
\frac{\partial\mathbf u}{\partial x_b}
=
-\mathbf K^{-1}
\left[
\sum_r
\frac{\partial\mathbf K}{\partial\rho_r}
\frac{\partial\rho_r}{\partial x_b}
\mathbf u
\right].
$$

For hundreds of thousands or millions of design variables, performing a new linear solve for every $x_b$ would be impractical.

The authors therefore introduce an adjoint variable for every **cluster**, rather than every element.

For cluster $i$,

$$
\boxed{
\mathbf K\boldsymbol{\lambda}_i
=
\sum_{a\in\Omega_i}
\frac{\partial\sigma_i^{PN}}
{\partial\sigma_a^{vM}}
\mathbf B_a^T
\mathbf E^T
\frac{\partial\sigma_a^{vM}}
{\partial\boldsymbol{\sigma}_a}.
}
$$

This is one of the most important computational implications of clustering:

$$
\boxed{
\text{Number of stress adjoint solves}
\approx
\text{number of stress clusters}.
}
$$

So if

$$
n_c\ll n_e,
$$

the sensitivity calculation becomes dramatically more practical.

---

# 20. Modeling Consideration: Point Loads

The paper emphasizes an issue that is easy to overlook in stress-constrained topology optimization.

A mathematical point load can create an unavoidable local stress concentration. Even making the surrounding domain fully solid may not bring that stress below the prescribed limit.

The authors therefore recommend either:

- distributing the load over several nodes, or
- making elements surrounding the load **non-design/passive solid elements**.

This is particularly relevant for realistic topology optimization because load introduction regions, attachments, joints, and boundary-condition regions often require passive material.

---

# 21. Mesh Size and Filter Radius

The filter establishes a minimum member thickness of approximately

$$
2r_0.
$$

Therefore, mesh resolution, filter radius, and stress limit cannot be selected independently.

If elements are too large relative to the desired structural member thickness, the optimizer may produce intermediate-density members because it cannot create sufficiently thin solid members while satisfying the stress constraint.

A finer mesh can instead permit those members to become thinner and fully solid.

---

# 22. L-Shaped Beam

The first main numerical example is the L-shaped beam.

The model uses:

- $L=200$ mm,
- thickness $=1$ mm,
- **6400 four-node quadrilateral elements**,
- one stress evaluation point per element,
- $E=71{,}000$ MPa,
- $\nu=0.33$,
- density $=2.8\times10^{-9}$ ton/mm³,
- stress limit $=350$ MPa,
- applied load $=1500$ N,
- **10 stress clusters**, and
- filter radius $r_0=1.5$ times the element size.

The material is representative of aircraft aluminum.

The L-shaped domain is especially useful because its internal reentrant corner creates a geometrical stress singularity.

---

# 23. Effect of Reclustering

The authors compare:

$$
\text{recluster every iteration},
$$

$$
\text{recluster every 50 iterations},
$$

and

$$
\text{never recluster}.
$$

For **stress-level clustering**, updating every iteration produces the best local stress control and the most uniform stress distribution.

If clusters are never updated, the constraints themselves can remain mathematically satisfied even though large regions develop excessive local stresses. This occurs because clusters constructed from the initial stress distribution cease to represent the evolving stress field adequately.

This is a particularly important result:

$$
\boxed{
\text{A fixed clustering map can become obsolete as topology evolves.}
}
$$

---

# 24. Stress-Level versus Distributed-Stress Clustering

For the L-beam, the distributed-stress approach produces weaker local stress control than stress-level clustering.

The results are also much less sensitive to how often the clusters are rebuilt.

The paper even demonstrates that only **three stress constraints** using stress-level clustering and reclustering every iteration can produce a topology that substantially avoids severe stress concentrations.

That is notable because the mesh contains thousands of elements.

---

# 25. MBB Beam

The second test problem is an MBB beam.

The model uses:

- half of the beam due to symmetry,
- $L=100$ mm,
- thickness $=1$ mm,
- **4800 elements**,
- **10 stress clusters**,
- the same material, load magnitude, and stress limit as the L-beam,
- filter radius $r_0=2$ element sizes.

Again, elements near the applied load are removed from the design-variable set to prevent an artificial load-induced stress concentration.

As with the L-beam, the authors find that

$$
\boxed{
\text{stress-level clustering + reclustering every iteration}
}
$$

provides the strongest stress control.

---

# 26. Comparison with Conventional Compliance Optimization

The comparison between P1, P2, and P3 is one of the paper's strongest results.

For the L-beam, conventional compliance optimization P3 places material directly into the internal corner.

This produces a topology containing a **geometrical stress singularity**.

The stress-constrained P1 formulation instead fundamentally reorganizes the topology around the corner, producing a much more even stress distribution and lower maximum stresses.

However, there is a cost:

$$
\boxed{
\text{better stress distribution}
\Longleftrightarrow
\text{lower stiffness/higher compliance}.
}
$$

For example, the L-beam comparison gives approximately:

| Formulation | Compliance |
|---|---:|
| P1: minimum mass + stress | 13,276 N mm |
| P2: compliance + stress + mass | 14,347 N mm |
| P3: conventional compliance | 10,960 N mm |

For the MBB beam:

| Formulation | Compliance |
|---|---:|
| P1 | 16,035 N mm |
| P2 | 16,530 N mm |
| P3 | 13,300 N mm |

---

# 27. Stress Constraints Can Change the Topology, Not Just the Shape

One of the paper's most important conceptual findings is that stress constraints do not simply make minor geometric corrections to a compliance-optimal structure.

They can produce a **fundamentally different topology**.

This is especially evident for the L-beam.

Starting with the already-converged compliance-optimal P3 design and then switching to P1 did **not** allow the optimizer to recover the desirable stress-constrained topology. The algorithm failed to obtain a feasible solution and remained close to the P3 topology.

This supports the authors' argument that stress constraints should be included **during topology generation**, rather than added only after a compliance-optimal topology has already been obtained.

---

# 28. Potential Weakness of Pure Minimum-Mass Stress Optimization

P1 contains no explicit stiffness requirement.

Consequently, although the design satisfies the aggregated stress constraints and minimizes mass, it can have relatively high compliance.

The authors therefore suggest supplementing P1 with constraints on quantities such as:

- stiffness,
- buckling,
- eigenfrequency,

or alternatively using P2 when mass is prescribed and both stiffness and stress performance are important.

---

# 29. Main Conclusions

The authors conclude that stress constraints make topology optimization more computationally complicated and expensive, but they can produce conceptual structures much closer to useful engineering designs.

Their preferred configuration is:

$$
\boxed{
\text{stress-level clustering}
+
\text{reclustering}
}
$$

because it produces relatively simple structures, efficiently avoids severe stress concentrations, and leaves only a small number of points exceeding the nominal stress limit.

Perhaps their strongest conclusion is that a conventional compliance-optimal topology followed by local shape optimization is **not necessarily equivalent** to performing stress-constrained topology optimization from the beginning. The stress constraints can alter the actual load-path topology.

---

# 30. Most Important Contribution

The key methodological contribution can be summarized as

$$
\boxed{
\text{Local stresses}
\rightarrow
\text{sort}
\rightarrow
\text{clusters}
\rightarrow
\text{modified P-norm}
\rightarrow
n_c\text{ constraints}.
}
$$

Instead of

$$
n_e
$$

stress constraints, the optimizer handles

$$
n_c\ll n_e.
$$

And because each aggregated constraint requires an adjoint,

$$
\boxed{
n_e\text{ stress constraints/adjoints}
\quad\rightarrow\quad
n_c\text{ clustered constraints/adjoints}.
}
$$

This makes clustering a natural middle ground between:

$$
\boxed{
\underbrace{\text{one global constraint}}_{\text{cheap, weak local control}}
\quad\longleftrightarrow\quad
\underbrace{\text{regional/clustered constraints}}_{\text{compromise}}
\quad\longleftrightarrow\quad
\underbrace{\text{one constraint per element}}_{\text{expensive, strong local control}}.
}
$$

---

# 31. Connection to the Duysinx–Sigmund Paper

This paper directly builds on the problem highlighted by Duysinx and Sigmund.

Duysinx and Sigmund essentially considered the two extremes:

$$
\text{local}
\qquad\text{vs.}\qquad
\text{global P-norm}.
$$

Holmberg et al. argue that neither extreme is ideal in practice. Local constraints become computationally expensive, while one global aggregate sacrifices too much spatial information. They therefore occupy the middle ground:

$$
\boxed{
\text{Duysinx/Sigmund global aggregation}
\rightarrow
\text{Holmberg regional/clustered aggregation}.
}
$$

The paper explicitly cites global aggregation as computationally attractive but potentially unacceptable in terms of local stress control, which motivates their clustered formulation.

---

# 32. Particularly Relevant Point for CalTop

This paper provides a strong mathematical basis for the **regional stress constraints** being considered for CalTop.

Suppose the current implementation has one global constraint:

$$
g_{\mathrm{stress}}
=
\left[
\frac{1}{N}
\sum_{e=1}^{N}
\left(
\frac{\sigma_e}{\sigma_{\max}}
\right)^p
\right]^{1/p}
-1
\leq0.
$$

Holmberg's approach suggests replacing this with

$$
g_i
=
\left[
\frac{1}{N_i}
\sum_{e\in\Omega_i}
\left(
\frac{\sigma_e}{\sigma_{\max}}
\right)^p
\right]^{1/p}
-1
\leq0,
\qquad
i=1,\ldots,n_c.
$$

For approximately $10^6$ element/design-variable problems, this means that there is no need for anything remotely approaching $10^6$ local constraints.

Instead, one could have, for example,

$$
n_c=10,\;20,\;50,\;\text{or }100
$$

regional stress constraints.

The computational implication for the adjoint implementation is important:

$$
\boxed{
\text{one stress cluster}
\approx
\text{one stress adjoint RHS/solve}.
}
$$

Therefore, moving from one global constraint to 20 clusters would approximately change the stress-adjoint workload from one adjoint system to 20, rather than to nearly one million.

The paper also suggests an interesting alternative to a **geometric regional decomposition**. The clusters do not necessarily have to correspond to fixed spatial regions such as spanwise wing-box sections. Holmberg et al. instead group elements dynamically according to **stress level** and periodically rebuild those groups as the topology evolves.

That gives two conceptually different options for CalTop:

$$
\boxed{
\text{Geometric clustering}
}
$$

where

$$
\Omega_i=\text{fixed physical region},
$$

versus

$$
\boxed{
\text{Stress-level clustering}
}
$$

where

$$
\Omega_i=\text{elements having similar current stress}.
$$

For an aircraft wing box, the former gives clearer engineering interpretation and explicit regional control, while the latter follows the methodology of this paper and makes the P-norm a better approximation to the local stresses within each cluster.

Most importantly, Holmberg et al. show why clustering is not simply a computational shortcut. The way the elements are assigned to clusters directly controls how faithfully the aggregated constraints represent the underlying local stress field.

