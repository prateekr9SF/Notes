This is a verbatim summary of "New developments in handling stress constraints in optimal material distribution" by Duysinx and Sigmund. 

By their very nature, stress constraints are local constraints which result in large scale optimization problems that are often expensive to solve.  Here, in order to reduce the computing effort, we explote an alternative technique based on an equivalent global (integrated) constraints. 

We define two global stress constraints based on the :

1) p-norm
2) p-mean

of the $\epsilon$-relaxed overall stress criteria in the finite elements. 

We present a new formulation of the $\epsilon$-relaxation technique which is better suited to topology optimization of continuum structures and which makes the relaxation process automatic. 

The p-mean and p-norm functions are bound by lower and upper value of the maximum value of the $\epsilon$-relaxed overall stress criterion. 

Even if the use of integrated constraints leads to a reduction of the computing time by one or two orders of magnitude, they definitely give a weaker control of local stress level. 

## Effective stress criterion for SIMP model

Following the approach develoeped by Duysinx and Bendsoe, we consider an overall stress criterion which aims to control the stress state in the microstructure. For SIMP materials, a consistent model of the strength properties is also given by a power law model with the same exponent. A consistent overall von Mises failure criterion for porous composites is given by:

$$
\frac{\sigma_{VM}}{\rho^p} = \sigma_l
$$

where $\sigma_l$ is the allowable stress limit for solid material. 
## $\epsilon$-relaxed stress criterion

One major difficulty in topology optimization with stress constraints comes from the so-called singularity phenomenon. It results in the impossibility for the optimization algorithms to create or to remove holes in the material distribution during the optimization process. The origin of this phenomenon is now understood and explained in [[Study on topology optimization with stress constraints]].  For the sake of completeness, here is a brief explanation:

Low density regions sometimes remain highly strained. When the density decreases to zero in these regions, the limit of the stress state in the microstructure tends to a non-zero value and remains even higher than the stress limit. Therefore, the optimization procedure cannot remove the material in this region. The paradox is, that if the material in this region is totally removed, the stress constraint would obviously not be active. This discontinuity in the stress constraint at zero density is the origin of the problem. To circumvent the difficulty, Cheng and Guo applied a perturbation method, called the $\epsilon$-relaxation technique. The strategy replaces the solution of the singular problem with a sequence of perturbed non-singular problems which can be solved with classical optimization algorithms. 

The practical implementation of the $\epsilon$-relaxatin technique, which initially was developed for truss topology optimization problems, is not totally satisfactory for continuum-type topology optimization problems. The influence of the perturbation disappears for $\rho \rightarrow \infty$ , whereas it still has an influence upon the stress limit for solid material $\rho = 1$. Therefore, the reduction of the perturbation parameter $\epsilon$ leads to constraint violations and slows down the convergence of the optimization procedure. 

To overocome this dificulty we propose the following modification which improves the numerical efficiency of the procedure: Each stress constraint is replaced by the following set of perturbed constraints:

$$
\rho \bigg( \frac{\sigma_{VM}}{\rho^p \sigma_l} -1 \bigg) \leq \epsilon - \epsilon \rho
$$
$$
1 \geq \rho \geq \epsilon^2
$$

This new relaxation form of the stress constraints is similar to the original relaxation technique developed in Cheng and Guo in the sense that the mapping between $\epsilon$ and perturbed problems and their optimal solutions are still continuous. However, one can easily see that the perturbation vanishes for $\rho = 1$ so that the solution remains feasible  when $\epsilon$ is reduced. 

Once can interpret the physical mechanism of the relaxation by rewriting the first of the two constraints above. If $\epsilon \geq 0$, the perturbed stress constraint can be rewritten as:

$$
\frac{\sigma_{VM}}{\rho^p} \leq \sigma_l (1 - \epsilon + \epsilon/\rho)
$$


## Integrated relaxed stress constraint

In the Duysinx and Bendsoe, the stress is treated as a local constraint, i.e. for every finite element. This formulation offers a full local control of the stress state, but also it dramatically increases the size of the optimization problem and this the computation time of the solution. 

Here we propose an alternative approach to the sue of local constraints based on an integrated version of the $\epsilon$-relaxed failure criterion. As we will show, a global stress constraint simplifies the computational complexity of the optimization problem at the expense of a weaker control of the local stress state. 

A known approach to circumvent local constraint is to use equivalent global (usually integrated) constraints. This technique has been applied to continuum-type topology optimization with stress constraints before, however Chen and Yang did not take the singularity problem into account. 

One of the original aspects of the present work is to include both the $\epsilon$-relaxation technique that alleviates the singularity phenomenon and the use of effective stress criterion into the global type constraint. 

As integrated criteria, we propose to consider two global measures of the relaxed distributed stress criterion:

### p-norm

The first global measure is the p-norm of the relaxed stress criterion:

$$
\bigg[ \sum_{e=1}^{N} max(0, \frac{\sigma_{VM,e}}{\rho_e^\eta \sigma_l} + \epsilon - \epsilon/\rho_e)^p \bigg]^{1/p} \leq 1
$$

where $\eta$ is the SIMP penalty parameter.

### p-mean

The second global stress constraint is the p-mean of the relaxed stress criterion. 


$$
\frac{1}{N}\bigg[ \sum_{e=1}^{N} max(0, \frac{\sigma_{VM,e}}{\rho_e^\eta \sigma_l} + \epsilon - \epsilon/\rho_e)^p \bigg]^{1/p} \leq 1
$$



Implementation issues and differences in the two global criteria are discussed in the following:

As the relaxed stress criterion can take negative values, one must consider the maximum value of the relaxed stress criterion and zero. This prevents negative value relaxed criteria to contribute to the norms. Negative values of the relaxed criterion only appear for low stressed elements which are not critical and which therefore, can be truncated without influencing the global constraint. Furthermore, the function remains continous up to derivative $p-1$, so that the constraint remains sufficiently smooth. 


## Properties of p-norms and p-means
In order to simplify the notations, we define $|| \sigma_e^* ||$ to be the relaxed stress criterion computed in element $e$ as:

$$
||\sigma_e^*|| = max \bigg[0, \frac{\sigma_{VM,e}}{\rho_e^\eta \sigma_l} + \epsilon - \frac{\epsilon}{\rho_e} \bigg]
$$

The asymptotic values of the p-norm and p-mean stress constraints when p tends to infinity can be found as:

$$
\lim_{p \to \infty} 
\left[ \sum_{e=1}^{N} \left( \|\sigma_e^*\|^p \right)^{1/p} \right] 
= \max_{e=1,\dots,N} \|\sigma_e^*\| \tag{11}
$$

$$
\lim_{p \to \infty} 
\left[ \frac{1}{N} \sum_{e=1}^{N} \left( \|\sigma_e^*\|^p \right)^{1/p} \right] 
= \max_{e=1,\dots,N} \|\sigma_e^*\| \tag{12}
$$





It can be proved that if $p \leq q \leq \infty$ then the p-norm has the property 

$$

\bigg[ \sum_{e=1}^{N} (|| \sigma_e^*||^p)^{1/p} \bigg] \geq \bigg[ \sum_{e=1}^{N} (|| \sigma_e^*||^q)^{1/q} \bigg] \geq \max_{e=1,\dots,N} \|\sigma_e^*\|
$$

while the p-mean has the property:

$$
\bigg[  \frac{1}{N}\sum_{e=1}^{N} (|| \sigma_e^*||^p)^{1/p} \bigg] \leq \bigg[ \sum_{e=1}^{N} (|| \sigma_e^*||^q)^{1/q} \bigg] \leq \max_{e=1,\dots,N} \|\sigma_e^*\|
$$

From the above asymptotic behaviors, once can conclude that:

$$
\bigg[  \frac{1}{N}\sum_{e=1}^{N} (|| \sigma_e^*||^p)^{1/p} \bigg] \leq \max_{e=1,\dots,N} \|\sigma_e^*\| \leq \bigg[\sum_{e=1}^{N} (|| \sigma_e^*||^p)^{1/p} \bigg]

$$
Tis means that for a given $p$, the maximum stress value is always bounded above my the p-norm and from below by the p-mean. 


## Practical implementation

From the asymptotic behavior of the p-norm and p-mean measures, once can conclude that one needs to chose the parameter value $p$ as high as possible to control the maximum value of the stress criterion. However, when $p$ increases, the p-norm and p-mean problems become ill-conditioned. See ref 11. The global constraint is influenced by only one peak value of the criterion while the other dangerous contributions are ignored. The optimization algorithms tries to reduce this peak while the stress constraints may become violated in other places. This generally leads to an oscillating behavior and can lead to a failure of the optimization procedure. 

Consequently, the choice of parameter $p$ must result from a compromise. From our numerical experiments, good results are observed with $p = 4$. 

## Numerical optimization procedure

The major advantage of a global constraint versus local constraints is the decrease in the size of the optimization problem. The complexity of the related optimization problems is much lower and the computational tie can be reduced by one or two orders of magnitude. 

However, the design problem becomes less easy to solve because the many stress constraint have to be controlled through one constrained function. Often, quite large constraint violations can be observed and sometimes they lead to failure of the optimization procedure. 

As in Duysinx and in Duysinx and Bensoe, we use a mathematical programming approach to solve the optimization sub-problems becasue of its flexibility and its robustness to attacking large scale optimization problems with many design variables and many constraints. 


## Sensitivity analysis

The equilibrium equations of the system after discretization by finite elements writes:

$$
\mathbf{K}q = f
$$

where $K$ is the structural stiffness matrix, $q$ is the generalized displacement vector and $f$ is the load vector. When the overall stress in the finite element is written in a vector form, it is given by $\sigma^* = Tq$ where $T$ is the stress matrix of the element. Similarly, once can write the equivalent von Mises stress as:

$$
\sigma_{VM}^2 = q^T T^T VTq = q^TMq
$$

where $M=T^TVT$ and the matrix $V$ allows one to compute the von Mises equivalent stress.

As the stress matrix $T$ depends linearly on the stiffness matrix, one has $T = \rho^\eta T_0$, where $T_0$  is the stress matrix of the element with a density of 1. The effective von Mises stress of the porous SIMP material is

$$
\sigma_{VM}/\rho^{eta} = \sqrt(q^T M^0q)
$$
where $M^0=T^{0^T}VT^0$$. The matrix $M^0$ is the von Mises stress matrix of the full solid element. 

The relaxed stress criterion $|| \sigma_e^8 ||$ then writes

$$
||\sigma_e^*|| = \frac{\sqrt(q_e^T M_e^0 q_e)}{\sigma_l} + \epsilon - \frac{\epsilon}{\rho_e}
$$

and the p-norm stress criterion is given by

$$
g = \bigg[ \sum_{e \in E^+} ( \frac{\sqrt(q_e^T M_e^0 q_e)}{\sigma_l} + \epsilon - \frac{\epsilon}{\rho_e})^p \bigg]^{1/p}
$$



where the set $E^+$ is the set of all elements in which the relaxed stress criterion $|| \sigma^*_e||$ is positive 

A preliminary result is to calculate the derivative of the relaxed effective von Mises criterion $|| \sigma_e^* ||$ in the element $e$:

$$
\frac{\partial || \sigma_e^* ||}{\partial \rho_i} = \frac{q^T M_e^0}{\sigma_l \sqrt(q^T M_e^0 q)}K^{-1} \bigg( \frac{\partial f}{\partial \rho_i} - \frac{\partial K}{\partial rho_i}q \bigg) + \frac{\epsilon}{\rho_i^2} \delta_{ie}
$$

where $\delta_{ie}$ is the Kronecker symbol that is 1 when $i = e$ and 0 if $i \neq e$.

The derivative of the p-norm constraints is then given by

$$
\frac{\partial g}{\partial \rho_i} = \bigg[ \sum_{e \in E^+} (|| \sigma_e^* ||)^p  \bigg] ^{(1/p) -1} \bigg[ \sum_{e \in E^+} (|| \sigma_e^* ||)^{p-1} \frac{\partial || \sigma_e^*||}{\partial \rho_i} \bigg] 
$$



By combining the two last results and by grouping the terms which depend on the sum over elements $e$, one gets:

$$
\frac{\partial g}{\partial \rho_{i}} = \bigg[\sum_{e \in E^+} (|| \sigma_e^* ||)^p \bigg]^{(1/p)-1} \bigg[ \tilde{q}^T \bigg( \frac{\partial f}{\partial \rho_i} - \frac{\partial K}{\partial \rho_i}q \bigg) + (|| \sigma_i^*||)^{p-1}) \frac{\epsilon}{\rho_i^2} \delta_{iE} \bigg]
$$



where $\tilde{q}$ is the adjoint displacement, solution of the adjoint system:

$$
K\tilde{q} = \bigg[ \sum_{e \in E^+} \frac{(|| \sigma_e^*||)^{p-1}}{\sigma_l \sqrt(q^T M_e^0q)}M_e^0 q \bigg]
$$
