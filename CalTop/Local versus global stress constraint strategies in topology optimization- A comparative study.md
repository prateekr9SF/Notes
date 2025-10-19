

## Introduction

In practice, structural design problems are subject to several types of design constraints and among them are often local stress failure criteria. In the literature, it is acknowledged that, from a physica point of view, stress-constrained problems are essentially different from compliance-based problems. While the latter presents a much simpler formulation, the former presents well-known challenges inherent to the stress constraints and to the fixes grid representation of the design domain

	1. The local nature of the stress failure criterion
	2. The singulairy phenomenon
	3. The artificial stress concentration at the jagged interfaces between solid and void phases Refs 2-5).


One of the challenges in solving stress-constrained problems using very fine meshes is the local nature of the stress failure criterion, which implies a large number of stress constraints in the discretized model.

Usually, there is one stress constraint per element in the mesh, resulting in optimization problems with very large numbers of design variables and constraints. From a computational point of view, topology optimization problems subjected to global failure criteria are much easier to solve, since the sensitivity analysis is performed at the cost of one adjoint problem only, allowing use of the MMA to solve the problem efficiently. 

The stress-constrained problem, on the other hand, is not trivial and requires use of some strategy to handle the large number of constraints, in order to avoid the gradient computational of each stress constraint individually, which in turn would be impracticable for industrial applications. 

Nowadays there are several techniques for handling this difficulty, the most popular ones being global aggregation techniques. The strategy behind aggregation techniques is quite simple: first the original formulation is rewritten by limiting the maximum stress value instead of the local stresses at all domain points. Then, a smooth maximum approximation as the P-norm function is employed to replace the maximum operator, allowing sensitivity analysis at the cost of one adjoint problem only. In order to properly represent the original problem, however, high values of $P$ should be sued, which may lead to oscillations and failure of the optimization procedure. 

Verbart et al have demonstrated that on can employ high values as $P=60$ to address the problem using either the $P-mean$ or the lower bound $KS$ function providing nice results, although smaller values as $P=40$ are suggested by the authors to ensure numerical stability. Alternatively, Le et al, Paris et al, and Holmberg et al have proposed use of regional stress measures, where the constraints are aggregated into smaller goups instead of a single global constraint, allowing the use of lower values of $P$ to address the problem, with the drawback of requiring solution of additional adjoint problems to perform the sensitivity analysis. 

In this article, a numerical comparison between global solution strategies based on the P-mean function and local solution strategies based on the AL method is presented. 

The P-mean function is chosen instead of the P-norm as it leads to a smooth maximum approximation whose error of estimation is less dependent on the number of input arguments. Following Fernandez at al (see Ref 25), for the same data distribution, the amount of data does not affect the P-mean function, but it affects the P-norm, justifying the mesh independent behavior of the P-mean approach for topology optimization problems with maximum length scale constraint addressed in their paper. 

## Stress-constrained topology optimization

In this article, stress-constrained colume minimization problems are addressed. The goal s to find the topology of minimum structural volume that satisfies the stress failute criterion at all points of the design domain. 

The density approach to topology optimization is employed to formulate both problems:

	1 The design domain is discretized with a fixed mesh of finite elements (Eulerian approach)
	2. Each element is associated with a continous relative density which may thake values from 0 to 1. The topology design is then performed by an iterative process which uses some gradeint-based numerical optimization method to update the relative densities. The desnity filter with thresold projectio is applied to compute the relative densitirs in both formulations. 


## Global stress-constrained formulation 

A global stress constraint is defined as:

$$

\frac{max(\sigma_{eq}(\rho_e))}{f_{\alpha}(\sigma_y)} -1 \leq 0
$$

where $max[\sigma_{eq}(\rho_e)] = max[\sigma_{eq}^1, \sigma_{eq}^2, \sigma_{eq}^3...., \sigma_{eq}^{Nk}]$

Here, $\rho_e$ is the relative density for element $e$, $N_e$ is the number of elements, $\sigma_{eq}^{(k)}$ is the von Mises equivalent stress at point $k$ and $f_{\alpha}(\sigma_y)$ is the yield stress function. 

Using the maximum operator, however, prevents use of standard gradient-based optimization methods, since it is differentiable. A simple and effective way to solve this issue is to replace the maximum operator with a smooth approximation . Using this strategy in stress-constrained topology optimization was proposed by [[Stress]]
which presented the P-norm and P-mean aggregation functions as valid alternatives. 

As discussed, the value of $P$ should be small enough to ensure numerical stability and avoid divergence of the optimization procedure due to excessive nonlinearity. 

Since the seminal work by [[Stress]] , global stress-constrained formulations with smoothing by aggregation functions have become one of the most popular approach to handle stress constraints in topology optimization (see refs 37-46). 

Nowadays, there are plenty of alternative aggregation functions and solution strategies that can be employed to address the problem, the most popular being the P-norm/P-mean and upper/lower bound KS functions.  


The global stress constraint can now be re-written as:


$$
\bigg[\frac{1}{N_k} \sum_{k=1}^{N_k} \bigg( \frac{\sigma_{eq}^{(k)}(\rho)}{f_{\alpha}(\sigma_y)} \bigg)^{P} \bigg]^{\frac{1}{P}} -1 \leq 0
$$

where $P$ is a penalty factor that controls the accuracy of the approximation. For $P \rightarrow \infty$ the maximum value is recovered. What differentiates the P-mean function from the P-norm is the normalization factor $1/N_k$, which is not present in the latter. It is well know that the P-mean underestimates and the P-norm overestimates the maximum value for moderate P, both tending to maximum as $P$ increases. 

