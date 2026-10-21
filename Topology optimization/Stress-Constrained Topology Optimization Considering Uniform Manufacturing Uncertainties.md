# Paper Summary: Stress-Constrained Topology Optimization Considering Uniform Manufacturing Uncertainties

**Authors:** Gustavo Assis da Silva, André Teófilo Beck, Ole Sigmund  
**Journal:** *Computer Methods in Applied Mechanics and Engineering*  
**Volume:** 344, 2019, pp. 512–537

---

## 1. Overview

The paper develops a **robust stress-constrained topology optimization formulation that explicitly accounts for manufacturing uncertainty**.

The motivation is that most stress-constrained topology optimization formulations assume that the manufactured geometry exactly matches the optimized geometry. In reality, manufacturing processes can cause approximately uniform boundary variations, such as over-etching or under-etching, which effectively make structural members slightly thinner or thicker.

This is particularly important for stress-constrained designs because relatively small geometric changes can produce substantial changes in local stresses.

The authors therefore combine:

- density-based topology optimization,
- local von Mises stress constraints,
- SIMP material interpolation,
- density filtering,
- threshold projection,
- eroded/intermediate/dilated robust topology optimization,
- $\varepsilon$-relaxed stress interpolation,
- augmented-Lagrangian optimization,
- adjoint sensitivity analysis,
- and a special treatment of stresses at jagged voxel boundaries.

The main goal is to produce structures that remain stress-feasible despite uniform manufacturing variations.

---

## 2. Main Contributions

The paper identifies three primary contributions.

First, it develops a robust formulation for **volume minimization subject to local stress constraints under uniform manufacturing uncertainty**.

Second, it addresses the problem of **artificial stress concentrations at jagged boundaries** that arise when fixed-grid finite-element meshes are used in topology optimization.

Third, it validates the optimized structures using **body-fitted finite-element meshes**, demonstrating that the resulting designs remain approximately stress-feasible under the prescribed manufacturing variations.

An important point is that this paper is **not primarily about P-norm stress aggregation**. The authors explicitly retain local stress constraints and solve them using an augmented Lagrangian approach rather than aggregating them.

---

## 3. Deterministic Stress-Constrained Topology Optimization

The starting point is a conventional density-based topology optimization problem.

Each finite element has a relative density

$$
0 \leq \rho_e \leq 1,
$$

where:

- $\rho_e=0$ represents void,
- $\rho_e=1$ represents solid.

The deterministic problem minimizes structural volume:

$$
\min_{\boldsymbol{\rho}}
V(\boldsymbol{\rho})
=
\sum_{e=1}^{N_e}V_e\rho_e,
$$

subject to local stress constraints

$$
\frac{\sigma_{\mathrm{eq}}^{(k)}(\boldsymbol{\rho})}
{\sigma_y}
-1
\leq 0,
\qquad
k=1,\ldots,N_k,
$$

and structural equilibrium

$$
\mathbf K(\boldsymbol{\rho})
\mathbf U(\boldsymbol{\rho})
=
\mathbf F.
$$

Here, $\sigma_y$ is the yield stress and $\sigma_{\mathrm{eq}}^{(k)}$ is the von Mises stress evaluated at point $k$.

Thus, unlike formulations using a single global P-norm, the fundamental formulation imposes **local stress constraints**.

---

## 4. SIMP Stiffness Interpolation

The element stiffness is interpolated using SIMP:

$$
\mathbf k_e(\rho_e)
=
\left[
\rho_{\min}
+
(1-\rho_{\min})\rho_e^p
\right]\mathbf k_e^0.
$$

The authors use

$$
\rho_{\min}=10^{-9}
$$

to avoid singularity of the global stiffness matrix, and

$$
p=3.
$$

The SIMP penalization therefore discourages intermediate densities.

---

## 5. Stress Interpolation and the Stress Singularity Problem

Stress cannot simply be interpolated using the same SIMP expression because stress-constrained topology optimization suffers from the **stress singularity problem**.

The local stress is written as

$$
\boldsymbol{\sigma}_k
=
f_\sigma(\rho_k)
\mathbf C_0
\mathbf B_k
\mathbf u_k,
$$

where $f_\sigma$ is a stress interpolation function.

The authors employ the $\varepsilon$-relaxed formulation

$$
f_\sigma(\rho_k)
=
\frac{\rho_k}
{\varepsilon(1-\rho_k)+\rho_k}.
$$

The parameter $\varepsilon$ becomes especially important later in the paper because it affects stress accuracy near the solid-void boundary.

Rather than choosing it arbitrarily, the authors investigate its interaction with the projection parameters.

---

## 6. Robust Formulation: Eroded, Intermediate, and Dilated Designs

The central contribution is the introduction of **three physical density fields**:

$$
\boldsymbol{\rho}^{(e)},\qquad
\boldsymbol{\rho}^{(i)},\qquad
\boldsymbol{\rho}^{(d)},
$$

representing:

- **eroded design**,
- **intermediate design**,
- **dilated design**.

The intermediate topology represents the nominal design.

The eroded topology represents a structure in which solid regions become thinner.

The dilated topology represents a structure in which solid regions become thicker.

Conceptually,

$$
\boxed{
\text{Eroded}
\longleftrightarrow
\text{Intermediate}
\longleftrightarrow
\text{Dilated}
}
$$

represents the range of uniform manufacturing variation.

---

## 7. Robust Stress-Constrained Optimization Problem

The optimization minimizes the volume of the **dilated structure**:

$$
\min_{\boldsymbol{\rho}}
V(\boldsymbol{\rho}^{(d)}),
$$

while imposing stress constraints on all three structures:

$$
\frac{\sigma_{\mathrm{eq}}^{(k)}
(\boldsymbol{\rho}^{(e)})}
{\sigma_y}
-1
\leq 0,
$$

$$
\frac{\sigma_{\mathrm{eq}}^{(k)}
(\boldsymbol{\rho}^{(i)})}
{\sigma_y}
-1
\leq 0,
$$

$$
\frac{\sigma_{\mathrm{eq}}^{(k)}
(\boldsymbol{\rho}^{(d)})}
{\sigma_y}
-1
\leq 0.
$$

Three equilibrium systems must therefore be solved:

$$
\mathbf K(\boldsymbol{\rho}^{(e)})
\mathbf U^{(e)}
=
\mathbf F,
$$

$$
\mathbf K(\boldsymbol{\rho}^{(i)})
\mathbf U^{(i)}
=
\mathbf F,
$$

$$
\mathbf K(\boldsymbol{\rho}^{(d)})
\mathbf U^{(d)}
=
\mathbf F.
$$

The purpose is to ensure that not only the nominal structure but also structures representing plausible manufacturing deviations satisfy the stress criterion.

The authors minimize the **dilated volume**, rather than the intermediate volume, because previous robust-topology work showed that minimizing the intermediate volume can cause numerical instabilities.

---

## 8. Computational Cost of Robust Stress Constraints

The robust formulation substantially increases computational cost.

Relative to the deterministic problem, each optimization step requires **two additional equilibrium solutions**.

Furthermore, the number of stress constraints becomes three times larger.

For example, with

$$
N_e=10,000
$$

elements and one stress evaluation point per element, the problem contains approximately:

- $10,000$ design variables,
- $30,000$ local stress constraints.

This is because every element can have a stress constraint for each of the eroded, intermediate, and dilated fields.

---

## 9. Density Filtering and Threshold Projection

The physical density is generated from filtered densities using threshold projection:

$$
\rho_e
=
\frac{
\tanh(\beta\eta)
+
\tanh[\beta(\tilde{\rho}_e-\eta)]
}{
\tanh(\beta\eta)
+
\tanh[\beta(1-\eta)]
}.
$$

The filtered density is

$$
\tilde{\rho}_e
=
\frac{
\displaystyle\sum_{i\in\vartheta_e}
w(\mathbf x_i)V_i\rho_i
}{
\displaystyle\sum_{i\in\vartheta_e}
w(\mathbf x_i)V_i
},
$$

with weighting function

$$
w(\mathbf x_i)
=
R-\|\mathbf x_i-\mathbf x_e\|.
$$

Two projection parameters are particularly important.

### Threshold parameter $\eta$

Different values of $\eta$ produce the eroded, intermediate, and dilated structures.

### Projection sharpness $\beta$

The parameter $\beta$ controls how sharply the density transitions from void to solid.

As

$$
\beta\rightarrow\infty,
$$

the projection approaches a Heaviside function.

Small $\beta$ gives a smoother transition containing intermediate densities.

---

## 10. Why the Paper Does Not Use P-Norm Aggregation

The authors categorize existing stress-handling approaches into:

1. **global approaches**,
2. **regional approaches**,
3. **local approaches**.

Global and regional methods commonly employ aggregation functions such as the **P-norm** or **Kreisselmeier-Steinhauser (KS)** function.

Local approaches instead retain many individual stress constraints, often using active-set or augmented-Lagrangian techniques.

This paper chooses the third route:

$$
\boxed{
\text{Local stresses}
+
\text{Augmented Lagrangian}
}
$$

and explicitly states that **no aggregation technique is employed**.

---

## 11. Augmented Lagrangian Method

The very large number of local constraints is handled using an **augmented Lagrangian method**.

Instead of sending all local stress constraints directly to a conventional constrained optimizer, the original problem is converted into a sequence of simpler optimization subproblems.

Conceptually,

$$
\text{Constrained problem}
\rightarrow
\text{Augmented Lagrangian}
\rightarrow
\text{Sequence of bound-constrained problems}.
$$

Each local stress constraint receives a Lagrange multiplier, while a common penalty parameter $r$ is used.

After solving each subproblem, the multipliers are updated based on the current stress violations.

The penalty parameter is increased only when feasibility is not improving sufficiently. This avoids increasing the penalty unnecessarily, because doing so increases the nonlinearity of the optimization subproblem.

---

## 12. Continuation of the Projection Parameter

The authors use continuation for the projection sharpness $\beta$.

The optimization begins with a relatively small $\beta$, producing a smoother problem. Once convergence is obtained, $\beta$ is increased and the previous solution is used as the initial condition for the next optimization problem:

$$
\beta_1
\rightarrow
\beta_2
\rightarrow
\cdots
\rightarrow
\beta_{\max}.
$$

Importantly, the previous:

- density design,
- Lagrange multipliers,
- penalty parameter,

are carried into the next continuation stage.

For the L-shaped example, the continuation is

$$
\boxed{
\beta=1\rightarrow4\rightarrow8
}.
$$

---

## 13. Jagged Boundary Stress Problem

One of the most important numerical issues discussed in the paper concerns **stress evaluation on voxel/fixed-grid boundaries**.

A topology represented on a fixed finite-element mesh does not generally have a smooth boundary. Instead, the boundary resembles a staircase.

These jagged interfaces create **nonphysical stress concentrations**.

Even more importantly, mesh refinement does not necessarily eliminate the problem.

Using a plate with a circular hole, the authors demonstrate that the maximum stress:

- overestimates the reference solution,
- oscillates strongly as the hole radius changes,
- and can exhibit stronger oscillations under mesh refinement.

Thus,

$$
\boxed{
\text{Mesh refinement alone}
\not\Rightarrow
\text{accurate boundary stresses}
}
$$

for the voxel-based representation.

---

## 14. Proposed Solution: Thin Intermediate-Density Boundary

Instead of applying stress smoothing or Interior Value Extrapolation, the authors propose allowing a **thin layer of intermediate material between solid and void regions**.

This is accomplished by limiting $\beta$.

A very large $\beta$ produces an almost instantaneous transition:

$$
\text{void}
\rightarrow
\text{solid}.
$$

A controlled $\beta$ instead produces

$$
\text{void}
\rightarrow
\text{thin intermediate-density layer}
\rightarrow
\text{solid}.
$$

This soft transition significantly improves the behavior of the calculated boundary stresses.

---

## 15. Derivation of the Limiting Projection Sharpness

A particularly useful result from the paper is the derivation of a maximum useful projection parameter.

For sufficiently large $\beta$, the maximum slope of the projection is approximately

$$
\tan(\alpha_{\max})
=
\frac{\beta}{2R}.
$$

The authors then prescribe a limiting slope corresponding approximately to one element width:

$$
\tan(\alpha_{\lim})
=
\frac{1}{l_e},
$$

where $l_e$ is the element size.

Equating the two gives

$$
\frac{\beta_{\lim}}{2R}
=
\frac{1}{l_e},
$$

and therefore

$$
\boxed{
\beta_{\lim}
=
\frac{2R}{l_e}
}.
$$

This provides a numerically motivated upper bound for projection sharpness rather than selecting $\beta_{\max}$ arbitrarily.

---

## 16. Interaction Between $\beta$ and $\varepsilon$

The paper emphasizes that $\beta$ cannot be considered independently of the stress interpolation parameter $\varepsilon$.

The authors systematically investigate

$$
\beta
=
2\beta_{\lim},
\quad
\beta_{\lim},
\quad
\frac{\beta_{\lim}}{2},
\quad
\frac{\beta_{\lim}}{4},
$$

together with

$$
\varepsilon=
0.05,\;0.1,\;0.2,\;0.3,\;0.5.
$$

Their results show that:

- excessively small $\varepsilon$ tends to **overestimate boundary stresses**,
- small $\varepsilon$ also creates strong stress oscillations,
- excessively large $\varepsilon$ tends to **underestimate stresses**,
- larger $\beta$ increases stress oscillations,
- a suitable combination of $\varepsilon$ and $\beta$ gives both reasonable stress magnitudes and smooth stress variation.

For their optimization examples, they select

$$
\boxed{\varepsilon=0.2}
$$

and generally find good behavior when

$$
\boxed{
\beta\leq\frac{\beta_{\lim}}{2}
}.
$$

---

## 17. L-Shaped Benchmark

The primary optimization example is an L-shaped domain.

The model contains

$$
102,400
$$

four-node square finite elements.

The filter radius is

$$
R=0.02.
$$

For this mesh,

$$
\beta_{\lim}=16,
$$

and therefore the authors choose

$$
\beta_{\max}
=
\frac{\beta_{\lim}}{2}
=
8.
$$

The continuation is

$$
1\rightarrow4\rightarrow8.
$$

The optimized design converges after **1222 iterations**.

The resulting eroded, intermediate, and dilated designs are nearly identical, except for a small hole in the eroded structure.

All three satisfy the local stress constraints within the prescribed 1% tolerance.

The optimized topology also naturally avoids the sharp reentrant corner of the original L-shaped domain, demonstrating how explicit stress constraints alter the geometry to remove stress concentrations.

---

## 18. Validation Using Body-Fitted Meshes

The authors do not simply trust stresses calculated on the voxel mesh.

They perform an independent validation.

For different values of $\eta$, they:

1. perform nodal averaging of the filtered density field,
2. extract a smooth contour,
3. generate a body-fitted unstructured mesh using Gmsh,
4. calculate stresses on the smooth geometry.

The body-fitted models use six-node triangular elements, with approximately **78,000 elements on average**.

This provides a direct comparison between

$$
\text{Voxel-based stress}
$$

and

$$
\text{Body-fitted stress}.
$$

The body-fitted results exceed the stress constraint imposed during optimization by only about **5%** for the primary L-shaped example.

The overall stress distributions between voxel-based and body-fitted models are also similar.

---

## 19. Stress Robustness Across the Manufacturing Range

The authors identify an important difference between compliance-based and stress-based robust topology optimization.

For compliance optimization, the **eroded structure is generally the critical structure**.

For stress-constrained optimization, that is not necessarily true.

The authors find active stress constraints throughout the range

$$
\text{eroded}
\rightarrow
\text{intermediate}
\rightarrow
\text{dilated}.
$$

In other words, stresses do not necessarily vary monotonically with uniform boundary dilation or erosion.

Therefore,

$$
\boxed{
\text{Checking only the eroded design is insufficient for stress robustness.}
}
$$

The entire range of manufacturing variations can contain critical designs.

---

## 20. Mesh-Dependency Study

The L-shaped problem is repeated using a coarser

$$
200\times200
$$

mesh containing

$$
25,600
$$

elements.

The resulting topology is essentially identical to that obtained with the finer 102,400-element mesh, but the underlying smooth geometry differs slightly.

Those small geometric differences matter significantly for stress prediction.

For the coarse mesh:

- voxel-based stresses exceed the constraint by up to **4.7%**,
- body-fitted stresses exceed it by up to **12.2%** over the meaningful comparison interval.

The authors therefore conclude that a finer mesh is desirable when accurate local stress behavior and robustness are important.

---

## 21. Eye-Bar Problem

The second major benchmark is an eye-bar problem.

It uses

$$
52,608
$$

four-node elements and threshold values

$$
\eta_d=0.4,\qquad
\eta_i=0.5,\qquad
\eta_e=0.6.
$$

Again,

$$
\beta:
1\rightarrow4\rightarrow8.
$$

The solution converges in **515 iterations**.

The eroded, intermediate, and dilated structures have essentially the same topology.

The robust formulation suppresses small holes near the loading region that can occur in conventional stress-constrained solutions.

Post-processing confirms that the structures remain within the prescribed 1% stress tolerance throughout

$$
\eta\in[0.4,0.6].
$$

---

## 22. Portal Problem

The final benchmark is a portal/frame-like problem containing

$$
125,538
$$

elements.

The authors use

$$
\eta_d=0.25,\qquad
\eta_i=0.5,\qquad
\eta_e=0.75,
$$

and again

$$
\beta_{\lim}=16,
\qquad
\beta_{\max}=8.
$$

The optimization converges after **897 iterations**.

The optimized structures avoid the reentrant corner associated with the triangular cut.

During post-processing,

$$
\text{Voxel stress violation}\leq1.3\%
$$

and

$$
\text{Body-fitted stress violation}\leq4.8\%.
$$

The maximum stress varies smoothly across the prescribed manufacturing range.

---

## 23. Sensitivity Analysis

The appendix derives analytical sensitivities using the **adjoint method**.

The augmented Lagrangian is separated into contributions from the three physical density fields:

$$
\mathcal L
=
V^{(d)}
+
\sum_{j\in\{d,i,e\}}
\mathcal L^{(j)}.
$$

The sensitivity with respect to the original design variable requires propagation through

$$
\rho_m
\rightarrow
\tilde{\rho}_n
\rightarrow
\rho_n^{(j)}
\rightarrow
\mathbf K^{(j)},\mathbf U^{(j)}
\rightarrow
\sigma_{\mathrm{eq}}^{(k)}
\rightarrow
\mathcal L.
$$

Thus, the derivative includes:

- density-filter derivatives,
- threshold-projection derivatives,
- SIMP stiffness derivatives,
- stress interpolation derivatives,
- structural response derivatives.

The displacement derivative is eliminated using the adjoint equation.

For each density field $j$,

$$
\mathbf K(\boldsymbol{\rho}^{(j)})
\boldsymbol{\lambda}^{(j)}
=
-\sum_{k=1}^{N_k}
h_k^{(j)}
f_\sigma(\rho_k^{(j)})
\hat{\sigma}_{eq}^{(k)}
\mathbf H_k^T
\mathbf a_k^{(j)}.
$$

Because there are three physical density fields,

$$
\boxed{
3\text{ adjoint systems are solved per sensitivity evaluation}
}
$$

corresponding to the:

- eroded field,
- intermediate field,
- dilated field.

---

## 24. Overall Computational Workflow

The paper's optimization workflow can be summarized as

$$
\boldsymbol{\rho}
$$

$$
\downarrow
$$

$$
\text{Density filter}
$$

$$
\downarrow
$$

$$
\left\{
\boldsymbol{\rho}^{(e)},
\boldsymbol{\rho}^{(i)},
\boldsymbol{\rho}^{(d)}
\right\}
$$

$$
\downarrow
$$

$$
\boxed{
3\;\text{structural analyses}
}
$$

$$
\downarrow
$$

$$
\boxed{
3N_k\;\text{local stress constraints}
}
$$

$$
\downarrow
$$

$$
\text{Augmented Lagrangian}
$$

$$
\downarrow
$$

$$
\boxed{
3\;\text{adjoint analyses}
}
$$

$$
\downarrow
$$

$$
\nabla_{\rho}\mathcal L
$$

$$
\downarrow
$$

$$
\text{Update design}.
$$

This is substantially more computationally demanding than ordinary compliance-based topology optimization, but it retains local stress information without resorting to stress aggregation.

---

## 25. Main Conclusions

The paper demonstrates that robust stress-constrained topology optimization requires more than simply applying the standard eroded/intermediate/dilated projection approach.

The **stress calculation itself must also be robust with respect to boundary variation**.

The authors show that this can be achieved through a consistent combination of

$$
\boxed{
\text{SIMP stiffness interpolation}
+
\varepsilon\text{-relaxed stress interpolation}
+
\text{limited projection sharpness}
}.
$$

In particular, their proposed relationship

$$
\boxed{
\beta_{\lim}
=
\frac{2R}{l_e}
}
$$

provides a practical way of linking projection sharpness to the filter radius and mesh size.

The numerical examples demonstrate that the resulting optimized structures remain approximately stress-feasible when converted from voxel-based representations to smooth, body-fitted geometries.

The method therefore provides a framework for producing **manufacturing-tolerant stress-constrained topologies whose maximum stresses are relatively insensitive to uniform boundary variations**.

---

## Central Takeaways

The primary conceptual message can be summarized as

$$
\boxed{
\text{Nominal stress feasibility}
\neq
\text{manufacturing-robust stress feasibility}.
}
$$

A topology that satisfies local stress constraints in its nominal geometry may cease to satisfy them after modest uniform manufacturing variations.

The authors therefore optimize the **eroded, intermediate, and dilated structures simultaneously**, while also ensuring that the numerical stress field near the solid-void interface behaves consistently under those boundary variations.

A second important takeaway is that the paper takes a distinctly **local-stress approach**:

$$
\boxed{
\text{No P-norm aggregation}
\rightarrow
\text{all local stresses}
\rightarrow
\text{augmented Lagrangian}.
}
$$

This distinction is important when comparing this work with P-norm or regional stress-aggregation approaches for large-scale stress-constrained topology optimization.