

**Ole Sigmund, Niels Aage, and Erik Andreassen (2016)**  
_Structural and Multidisciplinary Optimization_, 54(2), 361–373.

_Note: as with the preceding PETSc paper, this paper uses an **author–year reference style rather than numbered references**. I preserve those citations below exactly in that form._

## Density-Based Topology Optimization

The paper examines an important assumption frequently made in structural topology optimization: that Michell-like truss or frame structures represent stiffness-optimal material layouts. Michell structures have historically been used as benchmark solutions for topology optimization, including truss, homogenization, density-based, and level-set approaches. However, Sigmund et al. argue that restricting the topology to frame-like structures can substantially restrict the design space. For the compliance-minimization problems studied, allowing sheet-like structures in 2D and closed-walled shell structures in 3D can produce significantly greater stiffness than Michell-like designs. Numerical examples demonstrate stiffness improvements of up to approximately 80%, while idealized microstructural arguments indicate theoretical improvements exceeding 200%.

The connection to density-based topology optimization is particularly important. The SIMP method was originally motivated partly by the desire to obtain nearly discrete solid-void solutions that could be compared with analytical Michell structures (Zhou and Rozvany, 1991; Bendsøe, 1989). In SIMP, intermediate material densities are penalized so that the optimization tends toward solid and void regions. The authors point out, however, that agreement with Michell solutions should only be expected in the limit of very low material volume fractions, including low **local** volume fractions.

For two-dimensional problems, the authors contrast conventional penalized SIMP with the **variable-thickness-sheet formulation** of Rossow and Taylor (1973). In the variable-thickness formulation, element stiffness is directly proportional to the density design variable. The interpolation is written as

E(ρ)=Emin⁡+(E0−Emin⁡)ρp.E(\rho)=E_{\min}+(E_0-E_{\min})\rho^p.

For the variable-thickness problem, p=1p=1, whereas the penalized SIMP calculations use p=4p=4. The authors use Emin⁡=0.001E_{\min}=0.001. Their SIMP implementation is based on the 99-line MATLAB topology optimization code of Sigmund (2001).

A continuation strategy is used for penalized SIMP. The penalization begins at p=1p=1 and is increased by 0.2 every 50 iterations, or upon convergence, until the final value is reached. A sensitivity filter with a radius of 1.2 elements is initially employed to suppress checkerboarding, and the filter is switched off during the final iterations to obtain nearly discrete solid-void solutions. Importantly, this filter is deliberately kept small and is **not intended to impose mesh independence or a physical minimum length scale**.

## 2D SIMP Results

For the two-dimensional cantilever benchmark, the authors compare variable-thickness optimization, rank-2 homogenization, penalized SIMP with p=4p=4, Hashin–Shtrikman-based interpolation, truss topology optimization, and the analytical Michell/Chan solution. The penalized SIMP designs become increasingly Michell-like as the volume fraction decreases. At low volume fraction, the mesh resolution determines the number and thickness of the bars because the mesh itself provides the only effective length-scale restriction. Increasing the resolution therefore produces increasingly fine bars that approach the Michell solution.

However, the Michell-like SIMP solution is not the unrestricted compliance optimum. The variable-thickness-sheet solution consistently achieves lower compliance. At a volume fraction of f=0.125f=0.125, for example, the variable-thickness solution has a compliance of **42.11**, whereas the penalized SIMP solution has a compliance of **54.71**. Thus, the compliance of the truss-like penalized design is approximately **29% higher** than that of the sheet solution. The authors conclude that imposing a frame-like restriction significantly reduces the achievable stiffness and that the unrestricted compliance-optimal 2D structure is instead a variable-thickness sheet.

## 3D Density-Based Topology Optimization

The implications become particularly important in three dimensions. Unlike the 2D variable-thickness problem, a simple p=1p=1 interpolation is not physically appropriate for obtaining meaningful solid-void 3D structures. The authors state that conventional SIMP with a power-law exponent of approximately p=3p=3 or greater is required (Bendsøe and Sigmund, 1998). Nevertheless, when sufficiently fine meshes are used, the resulting 3D solid-void optimum tends toward **plate- and shell-like structures rather than truss-like Michell structures**.

The first 3D example is an extruded cantilever with a volume fraction of f=0.15f=0.15. The density-based code is a three-dimensional extension of the 99-line MATLAB implementation and employs the advanced multiscale preconditioners presented by **Amir et al. (2014)**. A filter radius of 1.2 element widths is again used only to prevent checkerboarding, and the filter is removed during the final iterations to obtain black-and-white solutions.

Mesh refinement has a dramatic effect on the resulting topology. The authors progressively refine the mesh from

16×32×416\times32\times4

to

96×192×24.96\times192\times24.

The coarse discretizations produce structures that appear distinctly truss-like. As the mesh is refined, however, the optimized topology progressively develops thin sheets and ultimately becomes predominantly sheet-like. The compliance decreases from **63.60** on the coarsest mesh to **47.44** on the finest mesh, meaning that the finest solution has approximately **34% lower compliance** than the coarse-mesh solution.

This is one of the paper's most important conclusions for large-scale density-based topology optimization: **a truss-like result from a 3D topology optimization calculation does not necessarily indicate that the physical optimum is truss-like.** It may instead indicate that the finite-element discretization is too coarse to represent thin sheet structures.

The same effect is observed when changing the volume fraction. At a fixed 48×96×1248\times96\times12 discretization, increasing the volume fraction causes the optimized topology to transition from truss-like toward sheet-like structures. The authors therefore conclude that both mesh resolution and volume fraction strongly influence whether a density-based 3D topology appears Michell-like.

## Minimum Length Scale and Filtering

The paper also demonstrates that filtering and regularization can fundamentally change the resulting structural topology. A minimum length-scale constraint prevents the optimizer from forming arbitrarily thin sheets. Consequently, sufficiently aggressive regularization can force an otherwise shell-like optimum into a Michell-like frame structure.

This is demonstrated using Michell's three-dimensional torsion-ball problem. The authors solve the problem using the parallel topology optimization framework of **Aage et al. (2015)**. One eighth of the domain is discretized using

160×192×192≈6 million elements,160\times192\times192\approx6\text{ million elements},

with a volume fraction of 0.020.02. A projection method based on Guest et al. (2004), Xu et al. (2010), and Sigmund (2007) is used to obtain black-and-white solutions.

Without a restrictive minimum length scale, the density-based optimizer does **not** produce the classical open Michell frame. Instead, it produces a nearly spherical **closed shell whose thickness varies spatially**, becoming thinner toward the center and thicker near the applied torques.

When the robust projection method of **Wang et al. (2011)** is used with a larger filter radius, the classical frame-like Michell structure reappears. The authors therefore show that the frame-like topology can be understood as a coarse-scale realization imposed by a minimum length scale rather than the unrestricted stiffness optimum.

The compliance difference is substantial. The analytical Michell prediction is approximately 255T2255T^2, while the optimized closed shell has a compliance of approximately 142T2142T^2 for ν=0\nu=0 and 184T2184T^2 for ν=0.3\nu=0.3. The frame-like numerical structure has a compliance of approximately 276T2276T^2. Consequently, the closed sphere is approximately **80% stiffer for ν=0\nu=0** and **39% stiffer for ν=0.3\nu=0.3** than the corresponding open frame.

## Torsion Example

The same phenomenon is demonstrated for a cylindrical rod under pure torsion. The density-based design domain contains approximately **2 million cubic finite elements** and has a volume fraction of f=0.136f=0.136. Without a minimum length-scale constraint, the optimizer produces a simple closed tube with compliance

Φ≈326T2,\Phi \approx326T^2,

which is close to the theoretical thin-tube value of 314T2314T^2.

When a minimum length scale is imposed using robust filtering, the topology changes into an open frame-like structure with compliance

Φ≈580T2.\Phi\approx580T^2.

Thus, enforcing a frame-like topology substantially reduces stiffness. The authors estimate that, in the limiting case, the shell should be approximately **54% stiffer** than the corresponding frame structure. They also cite the mesh-refinement study of **Villanueva and Maute (2014)**, which independently observed a transition from frame-like to closed-walled topology with increasing mesh resolution.

## CPU-Based Computational Methods

Although computational performance is not the primary focus of this paper, several aspects are directly relevant to CPU-based large-scale density topology optimization.

For the 3D cantilever, the authors use a three-dimensional extension of Sigmund's density-based MATLAB code together with the **multiscale preconditioning approach of Amir et al. (2014)**. That cited work specifically concerns multigrid-CG methods for efficient topology optimization.

For the much larger torsion-ball problem, the authors instead employ the fully parallel PETSc topology optimization framework of **Aage et al. (2015)**. This is the same PETSc framework discussed in the previous paper, allowing the approximately six-million-element density problem to be solved using distributed-memory parallel numerical methods.

PETSc also appears in the paper's numerical homogenization calculations. The authors use a three-dimensional homogenization code based on the methodology of **Andreassen and Andreasen (2014)** but employ the parallel solvers available through **PETSc (Balay et al., 2015)**. Their largest reported homogenization mesh contains

1203=1.728 million elements.120^3=1.728\text{ million elements}.

These calculations verify numerically that the effective bulk modulus of closed-walled cells approaches the theoretical upper bound and becomes increasingly superior to the corresponding open-walled topology as the volume fraction decreases.

Thus, unlike the preceding Aage et al. (2015) paper, **this paper does not primarily present or benchmark a new CPU solver architecture**. Instead, it _uses_ existing scalable CPU approaches—particularly multiscale-preconditioned solvers and the parallel PETSc framework—to obtain sufficiently fine 3D discretizations to reveal an important topology-optimization result: coarse computational meshes can themselves act as unintended geometric constraints.

## Implications for Large-Scale Density-Based TO

One of the strongest conclusions of the paper is therefore directly related to computational scalability. Large-scale computational capability is not valuable merely because it permits more design variables. Increasing mesh resolution can actually **change the class of topology that the optimizer is capable of discovering**.

The authors explicitly warn that coarse finite-element meshes introduce an artificial length scale. Thin sheets cannot be represented when the mesh is too coarse, so the optimizer is forced toward thicker frame-like members. Consequently, a seemingly reasonable Michell-like 3D topology may actually be a discretization artifact rather than the unrestricted minimum-compliance solution.

This also means that filtering must be interpreted carefully. A minimum length scale introduced intentionally through filtering or projection may be necessary for manufacturability, robustness, or numerical reasons, but it modifies the design problem. The resulting frame-like topology should therefore not automatically be interpreted as the unrestricted stiffness optimum.

The authors emphasize that their conclusions apply specifically to **pure stiffness/compliance optimization**. Thin sheets may perform poorly with respect to buckling, manufacturing constraints, permeability, or other practical considerations. Including these constraints can legitimately shift the optimum toward frame-like structures. In particular, the authors note that thin plates are more susceptible to buckling and argue that buckling constraints should ideally be incorporated into practical topology optimization formulations.

Overall, the central message of **Sigmund, Aage, and Andreassen (2016)** for density-based topology optimization is:

Coarse mesh / imposed length scale  →  Michell-like frame\boxed{ \text{Coarse mesh / imposed length scale} \;\rightarrow\; \text{Michell-like frame} }

whereas

Fine mesh / unrestricted compliance TO  →  thin sheets and closed shells.\boxed{ \text{Fine mesh / unrestricted compliance TO} \;\rightarrow\; \text{thin sheets and closed shells}. }

For large-scale CPU-based topology optimization, this provides an important motivation for scalable iterative solvers and parallel computing: **higher mesh resolution does not merely improve numerical resolution; it can remove artificial design restrictions and expose fundamentally different, lower-compliance topologies.** The paper ultimately argues that minimum-compliance continuum topology optimization should generally produce sheet- or closed-walled structures unless additional constraints are explicitly introduced that favor Michell-like designs.