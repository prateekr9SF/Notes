
# Paper

## *New Developments in Handling Stress Constraints in Optimal Material Distributions*

**Authors:** P. Duysinx and O. Sigmund  
**Affiliations:** Aerospace Laboratory, Institute of Mechanics, University of Liège; Department of Solid Mechanics, Technical University of Denmark.

This is an important early paper in **stress-constrained topology optimization**. It addresses two fundamental difficulties that remain central to stress-based topology optimization: the **stress singularity problem** associated with low-density elements and the enormous computational cost of imposing a separate local stress constraint on every finite element.

The paper develops two main ideas:

1. an **$\epsilon$-relaxation strategy** that regularizes local stress constraints and permits material to appear or disappear during optimization; and
2. an **integral/global stress constraint based on a P-norm** of the relaxed stresses, dramatically reducing the number of optimization constraints.

The paper also directly exposes the tradeoff that later work—including the da Silva et al. paper we just discussed—continues to investigate:

$$
\boxed{
\text{local stress constraints}
\;\Longleftrightarrow\;
\text{strong local stress control but high computational cost}
}
$$

versus

$$
\boxed{
\text{global P-norm constraint}
\;\Longleftrightarrow\;
\text{low computational cost but weaker local stress control}.
}
$$

---

# 1. Motivation

Traditional topology optimization was initially dominated by global objectives such as compliance. These quantities are computationally convenient because their sensitivities can be evaluated relatively efficiently.

Stress is fundamentally different because stress is a **local quantity**. If a finite-element model contains $N_e$ elements, a direct stress-constrained formulation can require approximately

$$
N_e
$$

separate constraints.

The authors identify recent work at the time on the $\epsilon$-relaxation method of Cheng and Guo and on physically consistent stress measures for porous materials as important steps toward making local stress-constrained topology optimization practical. Their objective is to extend these developments toward more computationally efficient formulations suitable for realistic problems, including multiple load cases and compliant mechanisms.

---

# 2. SIMP Material Model

The paper uses the **SIMP formulation** for the effective stiffness of the porous material.

The effective Young's modulus is

$$
E^*=\rho^\eta E^0,
$$

where:

- $E^*$ is the effective Young's modulus;
- $E^0$ is the Young's modulus of the solid material;
- $\rho$ is relative density;
- $\eta$ is the SIMP penalization exponent.

Thus,

$$
\rho=0
$$

corresponds approximately to void and

$$
\rho=1
$$

corresponds to solid material.

The important contribution here is that the authors do not interpolate only stiffness. They also formulate a corresponding **effective strength/stress criterion** for the porous material.

---

# 3. Effective Stress Criterion

For a porous SIMP material, the stress constraint must account for how the effective material strength changes with density.

The paper adopts the consistent overall von Mises criterion

$$
\frac{\sigma^*_{\mathrm{VM}}}{\rho^\eta}
\leq \sigma_l,
$$

where

- $\sigma^*_{\mathrm{VM}}$ is the effective von Mises stress;
- $\sigma_l$ is the allowable stress of the solid material.

The same exponent $\eta$ therefore appears in the effective stiffness and strength models.

This formulation is important because simply applying the solid-material yield stress directly to an intermediate-density SIMP element would not provide a consistent representation of the underlying porous material.

---

# 4. The Stress Singularity Problem

One of the central contributions of the paper is its treatment of the **stress singularity phenomenon**.

Consider an element whose density approaches zero:

$$
\rho\rightarrow0.
$$

Its stiffness vanishes, but its strain can remain large. Consequently, the stress measure associated with the underlying material can approach a finite nonzero value.

The difficulty is that when

$$
\rho=0,
$$

the element represents void, so physically there should be **no stress constraint**.

Thus the constraint behaves discontinuously near zero density.

The authors explain that this produces complicated and degenerate regions in the optimization design space. Conventional gradient-based algorithms relying on Kuhn–Tucker optimality conditions can therefore become unable to create or remove holes.

In other words, the optimizer can become trapped because reducing the density of an element toward zero appears to violate the stress constraint even though the element should eventually disappear.

---

# 5. $\epsilon$-Relaxation

The solution investigated in the paper is the **$\epsilon$-relaxation method** originally introduced by Cheng and Guo for truss topology optimization and adapted here for continuum topology optimization.

Instead of enforcing the original stress constraint directly, the authors solve a sequence of **regularized optimization problems**.

The relaxed stress constraint can be rearranged into the particularly intuitive form

$$
\frac{\sigma^*_{\mathrm{VM}}}{\rho^\eta}
\leq
\sigma_l
\left(
1-\epsilon+\frac{\epsilon}{\rho}
\right).
$$

This equation provides a clear interpretation of the method.

For

$$
\rho\approx1,
$$

the allowable stress remains approximately the physical material stress limit:

$$
\sigma_{\mathrm{allow}}\approx\sigma_l.
$$

However, as

$$
\rho\rightarrow0,
$$

the effective permissible stress increases because

$$
\frac{\epsilon}{\rho}\rightarrow\infty.
$$

Therefore,

$$
\boxed{
\rho\downarrow
\quad\Rightarrow\quad
\sigma_{\mathrm{allow,relaxed}}\uparrow.
}
$$

This temporarily relaxes the stress restriction in low-density regions.

---

# 6. Why the Relaxation Is Necessary

The relaxation has a very specific optimization purpose.

Without relaxation, an element being removed may encounter a stress violation before reaching

$$
\rho=0.
$$

The optimizer then cannot remove it.

With relaxation, the allowable stress becomes progressively less restrictive as density decreases. The optimizer can therefore move through the otherwise degenerate region and eventually eliminate the element.

The paper's **Figure 1** illustrates exactly this behavior by plotting relaxed allowable stress against density and comparing the Duysinx–Sigmund and Cheng–Guo relaxation approaches with the unrelaxed allowable stress.

This is a useful conceptual way of understanding stress relaxation:

$$
\boxed{
\text{Stress relaxation is primarily a mechanism for restoring topology-changing capability.}
}
$$

It is not simply a numerical trick for reducing stress values.

---

# 7. Continuation in $\epsilon$

The authors do not intend the relaxed problem to replace the actual stress-constrained problem permanently.

Instead, they solve a sequence of regularized problems while progressively decreasing

$$
\epsilon.
$$

Conceptually,

$$
\epsilon_0
>
\epsilon_1
>
\epsilon_2
>
\cdots
\rightarrow0.
$$

As $\epsilon$ decreases, the relaxed problem approaches the original stress-constrained problem.

The authors also develop an **automatic management strategy for $\epsilon$** so that the relaxation parameter is progressively reduced without requiring extensive user intervention.

This is an early example of the continuation strategies that have subsequently become very common in density-based stress topology optimization.

---

# 8. Problem with Fully Local Stress Constraints

Once the singularity problem has been regularized, another major issue remains: **computational cost**.

If the stress constraint is imposed independently on every element,

$$
g_e(\boldsymbol{\rho})\leq0,
\qquad
e=1,\ldots,N_e,
$$

the optimizer must potentially handle thousands or millions of constraints.

The paper emphasizes that local constraints provide excellent spatial control of stress but dramatically increase the size and solution time of the optimization problem.

This motivates their second major development.

---

# 9. Integral/Global Stress Constraint

Instead of retaining every element-wise constraint, Duysinx and Sigmund propose an **integral stress measure** based on the P-norm of the relaxed stresses.

In simplified notation, define a normalized relaxed element stress

$$
s_e
=
\max
\left[
0,\,
\frac{\sigma^*_{e,\mathrm{VM}}}
{\rho_e^\eta\sigma_l}
+
\epsilon
-
\frac{\epsilon}{\rho_e}
\right].
$$

The global constraint is then

$$
\left[
\sum_{e=1}^{N_e}
s_e^p
\right]^{1/p}
\leq1.
$$

This replaces

$$
N_e
$$

local stress constraints with

$$
\boxed{1\text{ global stress constraint}.}
$$

Crucially, the authors combine **P-norm aggregation with the $\epsilon$-relaxed stress measure**, so the global formulation also inherits protection against the singularity phenomenon.

---

# 10. Meaning of the P-Norm

The P-norm provides a smooth measure increasingly dominated by the largest stress values.

For normalized stresses $s_e$,

$$
S_P
=
\left(
\sum_e s_e^P
\right)^{1/P}.
$$

As

$$
P\rightarrow\infty,
$$

$$
S_P\rightarrow\max_e(s_e).
$$

Thus,

$$
\boxed{
P\uparrow
\quad\Rightarrow\quad
S_P\rightarrow s_{\max}.
}
$$

This is the mathematical foundation of global stress aggregation.

Instead of explicitly enforcing

$$
s_1\leq1,\quad
s_2\leq1,\quad
\ldots,\quad
s_{N_e}\leq1,
$$

the optimizer enforces a single smooth function of all stresses.

---

# 11. Local versus Global Formulation

The fundamental tradeoff identified by the paper is therefore:

| Local constraints | Global P-norm |
|---|---|
| One constraint per element | One aggregated constraint |
| Strong local stress control | Weaker local stress control |
| Large optimization problem | Much smaller optimization problem |
| Potentially expensive sensitivity evaluation | Much cheaper optimization |
| Direct physical interpretation | Approximation of local maximum |

The authors explicitly state that the global stress constraint simplifies the computational problem **at the expense of weaker control over local stresses**.

This point becomes extremely clear in their numerical examples.

---

# 12. L-Shaped Beam Example

The first numerical example is an **L-shaped domain**, which is particularly appropriate for stress optimization because of the strong stress concentration associated with the reentrant corner.

The problem minimizes structural volume while supporting a vertical load

$$
P=1~\mathrm{N}
$$

and respecting a stress limit

$$
\sigma_l=5~\mathrm{N/m^2}.
$$

The SIMP exponent is

$$
\eta=3,
$$

and the domain uses a regular square mesh with **35 × 35 elements per unit length**.

---

# 13. Local Stress Result

The problem is first solved using local stress constraints.

The resulting topology is shown in **Figure 3**.

Because stress is enforced element by element, the resulting material distribution directly reflects the prescribed allowable stress

$$
\sigma_l=5~\mathrm{N/m^2}.
$$

However, this requires a large optimization problem.

---

# 14. Global Stress Result

The authors then solve the same problem using an integral stress measure with

$$
p=4.
$$

This dramatically reduces computational cost.

The key comparison is striking:

$$
\boxed{
784\text{ local constraints}
\quad\rightarrow\quad
1\text{ global constraint}.
}
$$

The paper reports that the global optimization requires **much less computational time** because of this drastic reduction in optimization problem size.

However, there is an important consequence.

Although the integral stress measure is constrained to

$$
5~\mathrm{N/m^2},
$$

the **actual maximum local stress exceeds $5~\mathrm{N/m^2}$**.

The resulting structure is consequently lighter but contains higher local stresses.

This demonstrates one of the central limitations of low-order stress aggregation.

---

# 15. Minimum-Maximum-Stress Problem

The authors also investigate the reverse formulation: instead of minimizing volume subject to stress, they minimize the **maximum relaxed local stress** while fixing the amount of material.

The volume is restricted to

$$
30\%
$$

of the total design-domain volume, while the target stress used in the relaxed criterion is

$$
6~\mathrm{N/m^2}.
$$

The resulting topology is shown in **Figure 6**, while **Figure 7** demonstrates that the local stress distribution becomes approximately uniform.

The optimized maximum relaxed stress is reported as

$$
1.4586
$$

times the target value.

Therefore,

$$
\sigma_{\max}
=
1.4586(6)
\approx
8.75~\mathrm{N/m^2}.
$$

The resulting topology is similar to one obtained using a local stress limit around

$$
7.5~\mathrm{N/m^2}.
$$

This solution, however, is the **most computationally expensive** among the optimization cases considered. The authors report that up to roughly **1000 iterations** are required to obtain a precise solution.

---

# 16. Multiple-Load-Case Example

The second major numerical example is a square design domain subjected to **two load cases**.

The inner square region is clamped and excluded from the design domain. A

$$
50\times50
$$

finite-element mesh is used, resulting in

$$
2400
$$

design variables.

Because there are two load cases, a fully local formulation produces

$$
2\times2400
=
4800
$$

stress constraints.

This example demonstrates how quickly local stress constraints proliferate when multiple loading conditions are introduced.

---

# 17. Active Constraint Selection

The authors introduce an important computational strategy for the local formulation: **active constraint selection**.

Instead of processing all

$$
4800
$$

constraints continuously, only stresses sufficiently close to their bounds are retained.

The criterion used in the example is approximately

$$
g_e > 0.75\,g_{\mathrm{bound}}.
$$

In other words, constraints below roughly **75% of their bound** are temporarily ignored.

This reduces the active set to approximately

$$
1000
$$

constraints near convergence, although early iterations can still require approximately

$$
2000-3000
$$

stress constraints.

This is an important intermediate strategy between blindly retaining every constraint and globally aggregating everything.

---

# 18. Stress Sensitivity Analysis

The appendix provides the sensitivity analysis used for the stress constraints.

Structural equilibrium is

$$
\mathbf K\mathbf q=\mathbf f.
$$

Element stresses can be written as

$$
\boldsymbol{\sigma}
=
\mathbf T\mathbf q.
$$

For a stress component $\sigma_k$, the derivative with respect to design variable $z$ contains both explicit and implicit dependencies through the displacement solution.

The critical computational issue is that evaluating stress derivatives requires solving systems of the form

$$
\mathbf K\tilde{\mathbf q}
=
\tilde{\mathbf g}.
$$

The authors identify two possibilities:

- an **adjoint-load approach**, requiring solves associated with constraints;
- a **pseudo-load approach**, requiring solves associated with design variables.

The preferred approach therefore depends on the relative number of

$$
N_{\mathrm{constraints}}
$$

and

$$
N_{\mathrm{design\ variables}}.
$$

---

# 19. Von Mises Stress Sensitivity

The authors also exploit the quadratic structure of von Mises stress.

They write

$$
\sigma_{\mathrm{VM}}^2
=
\mathbf q^T\mathbf M\mathbf q,
$$

where

$$
\mathbf M
=
\mathbf T^T\mathbf V\mathbf T.
$$

The derivative then takes the form

$$
\frac{\partial\sigma_{\mathrm{VM}}}{\partial z}
=
\frac{1}{\sigma_{\mathrm{VM}}}
\left[
\mathbf q^T
\frac{\partial\mathbf M}{\partial z}
\mathbf q
+
2\mathbf q^T\mathbf M\mathbf K^{-1}
\left(
\frac{\partial\mathbf f}{\partial z}
-
\frac{\partial\mathbf K}{\partial z}\mathbf q
\right)
\right].
$$

The corresponding adjoint/virtual load is

$$
\tilde{\mathbf g}
=
\mathbf M\mathbf q.
$$

This formulation avoids separately differentiating every individual stress component before constructing von Mises stress.

---

# 20. Main Contributions of the Paper

The paper can therefore be viewed as introducing or consolidating **four major ideas** for stress-constrained density topology optimization:

1. **Physically consistent stress interpolation for SIMP materials**

   $$
   \frac{\sigma^*_{\mathrm{VM}}}{\rho^\eta}.
   $$

2. **$\epsilon$-relaxation of stress constraints**

   to overcome the stress singularity problem and permit topology changes.

3. **P-norm aggregation of relaxed stresses**

   $$
   N_e\text{ local constraints}
   \rightarrow
   1\text{ global constraint},
   $$

   dramatically reducing computational cost.

4. **Active constraint selection**

   as another mechanism for reducing the computational burden of local stress formulations.

---

# 21. Most Important Numerical Observation

The L-beam example captures the central result particularly well.

The local formulation requires

$$
784
$$

stress constraints.

The global formulation requires

$$
1.
$$

The global approach is therefore considerably cheaper, but its local maximum stress exceeds the nominal stress limit even when the global stress measure satisfies its bound.

Thus,

$$
\boxed{
\text{aggregation efficiency}
\quad\leftrightarrow\quad
\text{loss of local stress control}.
}
$$

This is essentially the fundamental problem that subsequent stress-aggregation literature tries to improve.

---

# 22. Connection to the da Silva et al. Paper

These two papers fit together particularly well.

Duysinx and Sigmund establish the basic logic:

$$
\text{local stresses}
\rightarrow
\text{relaxation}
\rightarrow
\text{P-norm aggregation}
\rightarrow
\text{one global constraint}.
$$

The later da Silva et al. study then asks, in effect:

> Is replacing all of those local constraints with one global aggregate actually the most efficient strategy once continuation and convergence behavior are considered?

The answer from da Silva et al. is more nuanced: global aggregation makes each optimization problem smaller, but obtaining strong local stress control requires sufficiently high $P$, and large $P$ creates substantial nonlinearities and continuation difficulties.

So there is an important evolution:

$$
\boxed{
\begin{array}{c}
\text{Duysinx \& Sigmund}\\
\text{Reduce local constraints using global aggregation}
\end{array}
}
$$

$$
\Downarrow
$$

$$
\boxed{
\begin{array}{c}
\text{Later work}\\
\text{How accurately and robustly can aggregation}\\
\text{recover the original local stress problem?}
\end{array}
}
$$

---

# 23. Relevance to Your Current CalTop Stress Formulation

This paper is especially relevant to the stress implementation you have been developing in CalTop because it separates **three different issues that should not be conflated**:

$$
\boxed{\text{stress relaxation}}
$$

addresses the **singularity problem**;

$$
\boxed{\text{P-norm aggregation}}
$$

addresses the **number of constraints and adjoint solves**;

and

$$
\boxed{\text{P-continuation}}
$$

addresses the **accuracy and numerical difficulty of approximating maximum stress**.

That distinction is important.

Your `sigrelax` parameter and `pexp` parameter are therefore doing fundamentally different mathematical jobs. A small relaxation parameter does not make a low-$P$ aggregate accurately reproduce maximum stress, while increasing $P$ does not by itself resolve the stress singularity associated with vanishing densities.

The two mechanisms work together:

$$
\boxed{
\text{SIMP}
+
\text{stress relaxation}
+
\text{P-norm aggregation}
+
\text{continuation}
}
$$

to make large-scale stress-constrained topology optimization computationally tractable.

The paper also gives strong historical motivation for the **regional aggregation strategy** we discussed earlier. A single global constraint gives maximum computational efficiency but poor spatial control, while thousands or millions of local constraints provide strong control at considerable computational cost. Regional P-norm constraints naturally sit between these two extremes:

$$
\boxed{
1
<
N_{\mathrm{regions}}
\ll
N_{\mathrm{elements}}.
}
$$

That provides a useful compromise for CalTop: preserve much more information about *where* high stresses occur without returning to one optimization constraint per finite element.