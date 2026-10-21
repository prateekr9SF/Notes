# Paper

## Local versus global stress constraint strategies in topology optimization: A comparative study

**Authors:** Gustavo Assis da Silva, Niels Aage, André Teófilo Beck, and Ole Sigmund  
**Journal:** *International Journal for Numerical Methods in Engineering*  
**Volume:** 122  
**Year:** 2021  
**Pages:** 6003–6036  
**DOI:** 10.1002/nme.6781

This paper is a comprehensive numerical comparison of **local versus globally aggregated stress constraints in density-based topology optimization**. Its central question is how to efficiently solve topology optimization problems in which stress must remain below an allowable value throughout the structure, potentially creating hundreds of thousands or millions of element-wise constraints.

The authors compare **eight strategies: four local and four global**, with particular attention to robustness, computational effort, continuation strategies, mesh dependence, stress feasibility, and final structural volume.

---

## Motivation

Stress-constrained topology optimization is considerably more difficult than conventional compliance minimization. The authors emphasize three fundamental issues:

1. The **local nature of stress constraints**.
2. The **stress singularity phenomenon**.
3. Artificial stress concentrations caused by jagged solid–void boundaries on fixed finite-element grids.

The first issue becomes particularly serious for large-scale problems. If every finite element receives its own stress constraint,

$$
g_e(\boldsymbol{\rho})
=
\frac{\sigma_{\mathrm{eq},e}(\boldsymbol{\rho})}
{\sigma_y}-1
\leq 0,
$$

then a model containing $10^6$ elements can effectively contain $10^6$ stress constraints. Computing independent gradients for every constraint would be prohibitively expensive.

This motivates two fundamentally different approaches.

**Local approaches** retain the individual stress constraints but incorporate them into an augmented objective or penalty formulation. The paper investigates both **augmented Lagrangian (AL)** and **exterior penalty (EP)** approaches.

**Global approaches** replace the large collection of local constraints by a smooth approximation of the maximum stress, such as a P-mean or P-norm. This can reduce millions of constraints to essentially **one differentiable global constraint and one adjoint problem**.

---

# Optimization Problem

The basic problem considered is **minimum-volume topology optimization subject to stress constraints**. In conceptual form,

$$
\min_{\boldsymbol{\rho}} V_f(\boldsymbol{\rho})
$$

subject to

$$
\sigma_{\mathrm{eq},e}(\boldsymbol{\rho})
\leq \sigma_y,
$$

$$
\mathbf K(\boldsymbol{\rho})\mathbf U=\mathbf F,
$$

$$
0\leq\rho_e\leq1.
$$

Here $\rho_e$ is the element density, $\mathbf K$ is the density-dependent stiffness matrix, $\mathbf U$ is the displacement vector, and $\sigma_{\mathrm{eq},e}$ is the equivalent stress.

An important point is that the paper is therefore **not primarily a compliance-minimization study**. The objective is material/volume reduction while satisfying stress limits.

---

# Local Stress Strategies

The local formulation retains the stress restrictions associated with individual locations in the structure. Instead of asking an optimizer such as MMA to handle every constraint directly, the authors incorporate the constraints using penalty-type formulations.

The four local strategies consist of variants of two families:

- **Augmented Lagrangian (AL)**
- **Pure exterior penalty (EP)**

The augmented-Lagrangian approach combines penalty terms with estimates of the Lagrange multipliers. Conceptually,

$$
\mathcal L(\boldsymbol{\rho},\boldsymbol{\lambda},r)
=
V_f(\boldsymbol{\rho})
+
\text{terms involving }
\lambda_e,\,
g_e(\boldsymbol{\rho}),\,
r.
$$

The penalty parameter $r$ is progressively increased during optimization. This is analogous, at the algorithmic level, to increasing $P$ in a global aggregation method: both are continuation procedures that progressively make the optimization problem represent the original stress-constrained problem more strongly.

A major attraction of the AL formulation is that the local constraints can still be handled efficiently without requiring one independent adjoint solution per element. The paper discusses how the AL formulation can retain all local stress constraints while performing sensitivity analysis at approximately the cost of a single adjoint problem.

---

# Global Stress Aggregation

The alternative is to replace all local stresses with their maximum:

$$
\max_e \sigma_{\mathrm{eq},e}
\leq \sigma_y.
$$

This produces only one constraint, but the maximum function is nondifferentiable and therefore unsuitable directly for conventional gradient-based optimization.

The authors consequently use a smooth aggregation function.

Their principal global aggregation function is the **P-mean**:

$$
\sigma_{\mathrm{PM}}
=
\left[
\frac{1}{N_k}
\sum_{k=1}^{N_k}
\left(
\frac{\sigma_{\mathrm{eq}}^{(k)}}
{f_\alpha(\sigma_y)}
\right)^P
\right]^{1/P},
$$

with constraint

$$
g_{\mathrm{PM}}
=
\sigma_{\mathrm{PM}}-1
\leq0.
$$

Here $N_k$ is the number of stress evaluation points and $P$ controls the approximation of the maximum. As

$$
P\rightarrow\infty,
$$

the aggregation increasingly approaches the maximum stress.

This gives the fundamental tradeoff examined throughout the paper:

$$
\boxed{
\text{larger }P
\quad\Rightarrow\quad
\text{better approximation of maximum stress}
}
$$

but also

$$
\boxed{
\text{larger }P
\quad\Rightarrow\quad
\text{greater nonlinearity and poorer numerical robustness}.
}
$$

The authors explicitly identify this as a compromise between accuracy of the maximum-stress representation and numerical stability.

---

# P-mean versus P-norm

This distinction is important.

The P-norm used in the supplementary investigation is

$$
\sigma_{\mathrm{PN}}
=
\left[
\sum_{k=1}^{N_k}
\left(
\frac{\sigma_{\mathrm{eq}}^{(k)}}
{f_\alpha(\sigma_y)}
\right)^P
\right]^{1/P},
$$

whereas the P-mean contains the factor $1/N_k$.

Consequently, for finite $P$:

- **P-mean tends to underestimate the maximum**.
- **P-norm tends to overestimate the maximum**.
- Both approach the actual maximum as $P\rightarrow\infty$.

The paper uses P-mean for its principal comparisons but later verifies its conclusions using P-norm and other aggregation functions.

---

# Why Continuation in $P$ Is Important

One of the paper's most important findings concerns **P-continuation**.

It might seem desirable simply to use something like

$$
P=100,\;200,\;\text{or}\;300
$$

from the beginning because this closely approximates maximum stress. In practice, this creates an extremely nonlinear optimization problem.

Instead, the authors progressively increase $P$:

$$
P_0
\rightarrow
P_1
\rightarrow
P_2
\rightarrow
\cdots
\rightarrow
P_{\max}.
$$

At low $P$, many stresses contribute meaningfully to the aggregate. As $P$ increases, the weighting becomes increasingly concentrated around the largest stresses.

Mathematically, this is visible from the sensitivity weighting. Terms in the derivative contain approximately

$$
\left(
\frac{\sigma_k}{\sigma_y}
\right)^{P-1}.
$$

Thus, when $P$ becomes large, stresses slightly below the maximum contribute progressively less to the gradient while the highest stresses dominate.

This explains why aggressive increases in $P$ can destabilize the optimization.

---

# Numerical Investigation

The primary benchmark is an **L-shaped structural topology optimization problem**. The authors perform extensive parameter studies to determine appropriate settings for each of the eight strategies.

They investigate parameters such as:

- Continuation rates.
- Maximum penalty parameters.
- Maximum $P$.
- Number of iterations allocated to parameter increases.
- Stress feasibility.
- Final volume fraction.
- Mesh refinement.
- Convergence behavior.
- Optimizer/subproblem strategy.

The study goes beyond simply showing a topology from each method. It deliberately asks how sensitive each approach is to the numerical continuation schedule.

---

# Major Numerical Result: Local Approaches Are Less Continuation-Sensitive

This is arguably the central conclusion.

The local strategies tolerate relatively aggressive continuation procedures. In contrast, global aggregation becomes increasingly sensitive as $P_{\max}$ becomes large.

For global strategies with

$$
P_{\max}=100
$$

or

$$
P_{\max}=300,
$$

insufficiently gradual continuation can cause the optimization procedure to diverge.

Therefore, achieving the theoretical advantage of a very large $P$ requires spending substantially more iterations gradually moving toward it.

The authors find that global methods become competitive with local methods when $P$ is roughly in the **100–300 range**, but only when sufficiently slow continuation is used.

---

# Fixed $P$ versus P-Continuation

The paper also considers avoiding aggressive P-continuation by keeping $P$ fixed.

For example,

$$
P=60
$$

provides substantially more flexibility in reducing the continuation effort. However, the price is:

- Additional iterations during stabilization.
- A less precise representation of maximum stress.
- Generally inferior optimized solutions compared with the strongest local approaches.

The authors therefore show that simply choosing a moderate fixed $P$ does not completely solve the aggregation problem.

---

# Stress Feasibility and Normalization

Another important issue is whether the final topology actually satisfies the original local stress constraint.

Because aggregation only approximates maximum stress, an apparently feasible aggregated constraint does not automatically guarantee

$$
\max_e\sigma_e\leq\sigma_y.
$$

The authors investigate two mechanisms for addressing this.

For several approaches, a **reduction factor on the allowable/yield stress** is required. Essentially, optimization is performed against a slightly more conservative allowable stress so that the actual maximum stress eventually satisfies the desired value.

The authors also investigate an **adaptive normalization strategy** for the global formulation. This allows stress feasibility to be achieved without requiring an externally prescribed reduction factor.

This is particularly important for global P-mean methods because P-mean is a lower-bound approximation of the maximum for finite $P$.

---

# Mesh Dependence

A particularly useful finding for large-scale topology optimization is that **both local and global strategies can produce nearly mesh-independent optimized volume fractions**, provided their controlling continuation parameters become sufficiently large.

For local approaches this requires sufficiently large

$$
r_{\max},
$$

whereas global approaches require sufficiently large

$$
P_{\max}.
$$

Thus, mesh refinement does not fundamentally invalidate either formulation, but it increases the importance of choosing sufficiently strong penalty/aggregation parameters.

---

# Comparison Among Local Strategies

Among the local approaches, the authors find the **augmented-Lagrangian strategies particularly effective**.

The AL formulation combined with MMA gives especially strong results. With sufficient continuation, it can obtain topologies comparable to a global P-continuation approach reaching approximately

$$
P_{\max}=300,
$$

while requiring fewer iterations.

The AL formulation coupled with SDM also performs better than the pure exterior-penalty approaches, although not as well as the MMA-based AL implementation.

Therefore, the advantage of local constraints is not simply that they enforce stresses directly—the particular optimization strategy used to handle those constraints matters substantially.

---

# Regional Stress Aggregation

The introduction also discusses a useful compromise between fully global and fully local constraints: **regional aggregation**.

Instead of

$$
N_e \text{ local constraints}
$$

or

$$
1 \text{ global constraint},
$$

the domain can be divided into $N_R$ regions:

$$
\Omega
=
\bigcup_{r=1}^{N_R}\Omega_r.
$$

Each region receives an aggregate constraint such as

$$
g_r=
\left[
\frac{1}{N_r}
\sum_{e\in\Omega_r}
\left(
\frac{\sigma_e}{\sigma_y}
\right)^P
\right]^{1/P}-1
\leq0.
$$

The advantage is that smaller groups allow lower $P$ values while retaining more local information. The disadvantage is that every regional aggregate generally introduces another adjoint problem.

The authors identify precisely this computational tradeoff.

---

# Alternative Aggregation Functions

Although P-mean forms the principal global method in the paper, Appendix C investigates four other aggregation approaches:

- **P-norm**
- **Lower-bound KS**
- **Upper-bound KS**
- **Heaviside aggregation**

The P-norm is defined as

$$
\sigma_{\mathrm{PN}}
=
\left[
\sum_{k=1}^{N_k}
\left(
\frac{\sigma_{\mathrm{eq}}^{(k)}}{f_\alpha(\sigma_y)}
\right)^P
\right]^{1/P}.
$$

The paper provides corresponding formulations for the lower- and upper-bound KS functions and the Heaviside aggregation.

Importantly, changing the aggregation function **does not fundamentally reverse the conclusions**. The supplementary comparison shows that these global alternatives do not outperform the local strategies in both performance and computational efficiency.

---

# Computational Interpretation

The paper highlights an interesting distinction between **cost per optimization iteration** and **total optimization cost**.

Global aggregation initially appears computationally attractive:

$$
N_e \text{ stresses}
\rightarrow
1 \text{ aggregate constraint}
\rightarrow
1 \text{ adjoint}.
$$

However, obtaining a sufficiently accurate maximum-stress representation requires high $P$, and high $P$ requires gradual continuation.

Consequently,

$$
\text{cheap/elegant constraint formulation}
\not\Rightarrow
\text{lowest total optimization cost}.
$$

The local AL method avoids the high-$P$ aggregation difficulty while retaining computationally efficient sensitivity evaluation. This is why the authors ultimately find it attractive for medium- and large-scale topology optimization.

---

# Key Quantitative Conclusions

The authors' numerical experiments lead to several specific observations.

1. Both local and global methods can obtain nearly mesh-independent volume fractions if sufficiently high $r_{\max}$ or $P_{\max}$ values are used.

2. Global aggregation becomes competitive with local methods at approximately

   $$
   100\lesssim P_{\max}\lesssim300.
   $$

   However, these large values require careful and relatively slow continuation.

3. Pure exterior-penalty local strategies produce results comparable with global aggregation around

   $$
   P_{\max}=100.
   $$

4. The MMA-based augmented-Lagrangian local strategy reaches results comparable with global P-continuation using approximately

   $$
   P_{\max}=300,
   $$

   but with fewer iterations.

5. Local strategies tolerate much more aggressive parameter continuation than global strategies.

6. Fixed $P=60$ can improve robustness but generally requires more stabilization iterations and gives poorer results than the strongest local approaches.

7. For alternative global aggregation functions—including P-norm and KS—the authors still find that careful continuation and large $P_{\max}$, often

   $$
   P_{\max}\geq100,
   $$

   are needed to approach the quality of local solutions.

---

# Authors' Overall Conclusion

The paper ultimately advocates addressing stress-constrained topology optimization through **local strategies**, particularly augmented-Lagrangian approaches, based on the numerical evidence in the study. The authors find these methods more efficient and less sensitive to continuation parameters for medium- and large-scale problems.

The broader lesson is not that global aggregation is ineffective. P-mean/P-norm aggregation can generate high-quality stress-constrained designs, and its single aggregated constraint makes it attractive for large FE models. The difficulty is that an accurate representation of the maximum stress requires a large $P$, while a large $P$ produces a highly nonlinear optimization landscape and therefore demands careful continuation.

A concise representation of the paper's central numerical issue is therefore

$$
\boxed{
P\uparrow
\quad\Longrightarrow\quad
\sigma_{\mathrm{agg}}\rightarrow\sigma_{\max}
\quad\text{but}\quad
\text{optimization nonlinearity}\uparrow
}
$$

while the local AL approach avoids this particular accuracy-versus-$P$ tradeoff.

For a large-scale framework such as CalTop, one especially relevant implication is the paper's comparison among **one global constraint, regional aggregates, and local AL constraints**. A single global P-norm is computationally convenient because it needs only one stress adjoint, regional aggregation offers greater spatial control at the expense of additional adjoints, and the local AL approach offers a fundamentally different route that avoids stress aggregation altogether.

This distinction is particularly useful when deciding whether to continue increasing `pexp`, partition the structural domain into regional P-norm constraints, or eventually implement a local augmented-Lagrangian stress formulation.

