## Paper

**Title:** _On benchmarking and good scientific practise in topology optimization_  
**Author:** **Ole Sigmund**, Technical University of Denmark  
**Journal:** _Structural and Multidisciplinary Optimization_, 2022, Vol. 65, Article 315.

### Summary

This educational paper by Ole Sigmund addresses a growing problem in topology optimization (TO): as the field expands and new algorithms, parameterizations, computational approaches, and applications appear, it has become increasingly difficult to determine whether a proposed method actually improves upon existing approaches. Sigmund argues that meaningful progress requires **fair benchmarking, quantitative comparisons, reproducibility, and critical evaluation of optimized designs**, rather than relying primarily on visually appealing results or qualitative claims. The paper is therefore essentially a set of recommendations for good scientific practice in topology optimization.

A major theme is the difficulty of making **direct comparisons between topology optimization methods**. Objective values from two methods cannot necessarily be compared simply because they solve nominally the same problem. Choices such as material interpolation, void stiffness, filtering, imposed length scale, boundary interpolation, and the amount of intermediate-density material can significantly affect the reported objective. Sigmund therefore argues that quantitative comparisons require essentially identical modeling assumptions. When this is impossible, comparison of appropriately thresholded solid–void designs provides a more meaningful basis. He demonstrates that even thresholding alone can substantially change the compliance of a benchmark design.

The treatment of **boundary conditions** receives particular attention. Traditional TO benchmarks often employ point loads and point supports, despite their mesh dependence and questionable physical representation. Using the MBB beam as an example, Sigmund demonstrates that replacing point boundary conditions with distributed, mesh-independent boundary conditions can change compliance by more than 12%, with the discrepancy potentially increasing as the mesh is refined. More importantly, the mesh-convergence behavior changes: compliance associated with point boundary conditions diverges, whereas distributed boundary conditions lead to convergence.

Sigmund also advocates **cross-checking optimized solutions**. Because topology optimization problems are generally non-convex, an apparently reasonable topology does not establish that the optimizer has found a good local minimum. One useful check is to evaluate designs optimized under different formulations or parameter settings using each other's models. If a design optimized for one condition performs worse under that condition than a competing design optimized for another condition, this can indicate optimization or convergence problems.

Another important warning concerns **visualization**. Claims of "smooth" or "crisp" boundaries can be misleading when the actual physics is still evaluated on a fixed finite-element grid. Sigmund recommends displaying the material or density distribution actually passed to the FE solver rather than only displaying an idealized geometric boundary. A smooth level-set representation, for example, does not automatically produce a more accurate physical model if it is subsequently mapped onto an ordinary fixed grid.

### Verification of optimized structures

One of the strongest recommendations in the paper is that optimized designs should be **post-evaluated using body-fitted meshes and established physics solvers**, particularly for problems more complicated than minimum compliance. Compliance optimization can be surprisingly tolerant of crude discretizations, but stress constraints, multiphysics problems, and fluid problems can be highly sensitive to jagged boundaries, element-centered stresses, finite p-norm approximations, and simplified treatment of void regions. Consequently, a topology that performs well inside the optimization model may not perform equivalently when represented as a physically realizable structure.

The example on page 5 illustrates this procedure particularly well: a density-based optimized structure is converted into a smooth contour, remeshed using a body-fitted mesh, and analyzed independently. The resulting compliance remains close to that predicted by the topology optimization model, providing independent confirmation of the design's performance. Sigmund also discusses volume corrections when designs are transferred between meshes because remeshing can slightly alter the material volume.

### Length scale, mesh convergence, and up-sampling

The paper emphasizes that studies claiming control of minimum feature size or manufacturability should explicitly show the **imposed length scale** in their figures and verify whether the resulting topology actually satisfies it. Sigmund demonstrates image-based morphological checks for identifying violations of minimum solid and void length scales. Importantly, violations can occur near the outer boundary even when the interior design appears to satisfy the imposed filter radius.

This philosophy is extended to **up-sampling and machine-learning-based approaches**. A high-resolution topology generated from a coarse solution should not automatically be interpreted as a high-quality fine-grid solution. Sigmund proposes evaluating the coarse solution, up-sampling it, evaluating the resulting fine-grid design, and then using that design as the starting point for a genuine fine-grid optimization. If post-optimization substantially improves the design, the up-sampled solution was not actually close to a fine-scale optimum.

### Convergence and benchmark problems

The paper makes an important distinction between **convergence criteria and stopping criteria**. Terminating because the maximum density change becomes small, the objective changes little, or a maximum iteration count is reached does not rigorously establish optimization convergence. Sigmund argues that true convergence should be associated with satisfaction of the appropriate optimality conditions. He notes that heuristic stopping criteria can be acceptable for practical calculations, but they must not be confused with convergence—particularly when comparing the computational efficiency of different algorithms.

For benchmark problems, Sigmund recommends using established examples whenever possible and documenting any modifications. He highlights the **MBB beam, force inverter, and area-to-point thermal problem** because they test different aspects of TO algorithms. The force inverter is particularly useful for testing adjoint formulations and sensitivity signs, while the latter two provide challenging tests of length-scale formulations. He also cautions against filling papers with numerous similar compliance examples that demonstrate essentially the same capability.

### Material interpolation and void stiffness

The choice of **material interpolation and minimum void stiffness** can strongly influence optimization results. This becomes particularly important at low volume fractions and in three-dimensional problems. Artificially large void stiffness may make a problem numerically easier to solve but can also allow nominally void regions to contribute substantially to structural stiffness, producing physically questionable designs. Sigmund specifically discourages minimum-stiffness ratios larger than 10−610^{-6} in the context discussed in the paper and again recommends body-fitted post-analysis to reveal such artifacts.

### Multiscale and large-scale topology optimization

Sigmund is also cautious about claims surrounding **multiscale topology optimization**. Multiscale designs should be compared against simpler single-scale solutions and theoretical reference bounds. For single-load minimum-compliance problems, he notes that optimal isotropic microstructures do not necessarily provide an advantage over conventional solid–void designs. Consequently, introducing microstructure should be justified by additional objectives or constraints—such as buckling, transport, or other physical requirements—and those claimed benefits should be explicitly evaluated.

The paper also challenges loose usage of the term **"large-scale" topology optimization**. Sigmund points out that millions of elements are achievable on PCs with optimized implementations, while state-of-the-art resolutions have reached billions of elements. In this context, he argues that problems containing fewer than one million elements should not be characterized as large-scale.

### Reproducibility and overall message

Finally, the paper emphasizes **reproducibility**. Authors should provide enough information—parameters, model settings, optimization settings, or preferably code—to allow others to reproduce reported results. Sigmund supports the topology optimization community's tradition of publishing compact educational implementations, while cautioning against publishing narrowly applicable code merely to create an additional publication.

The central message is that **a visually convincing topology is not sufficient evidence that a topology optimization method works well**. New methods should be quantitatively benchmarked against established approaches under equivalent conditions; boundary conditions and length scales should be mesh-independent; convergence should be demonstrated rather than assumed; complex designs should be independently post-evaluated; and authors should critically discuss cases where their proposed method does not deliver the anticipated improvement. Sigmund concludes that, after more than three decades of TO research, claims that results merely "look reasonable" are no longer sufficient—the responsibility lies with researchers to demonstrate improvements through reproducible and fair comparisons with the state of the art.