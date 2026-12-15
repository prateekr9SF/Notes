The finite element assembly procedure in CalTop is derived from the sparse matrix assembly routines of CalculiX and has been extended to support density-based topology optimization while retaining efficient shared-memory parallelism. The assembly process is organized into two stages. 

First, an element routine computes the local element stiffness matrix, mass matrix (if required), and load vector for each finite element. These local contributions are subsequently assembled into the global sparse system using a compressed sparse storage format consisting of the diagonal entries (ad), off-diagonal entries (au), row indices (iron), and column pointers (jq). 

Since the global sparsity pattern is constructed prior to assembly, no dynamic memory allocation of insertion of new nonzero entries is required during the solution process. Instead, each element contribution is directly accumulated into its corresponding preallocated sparse matrix location. The present implementation focuses on four-node linear tetrahedral (C3D4) elements, although the underlying framework retains support for multiple three-dimensional solid element formulations available in the original CalculiX implementation. 

To exploit shared-memory parallelism, the global element set is partitioned among OpenMP threads, with each thread processing an independent subset of elements. Rather than allowing multiple threads to simultaneously update a single global stiffness matrix, which would require frequent synchronization through atomic operations or critical sections, each thread assembles its contributions into thread-local copies of the sparse matrix arrays and right-had-side vector. 

Consequently, element stiffness calculations and sparse matrix updates proceed without race conditions or synchronizations overhead during the computationally intensive assembly phase. Once all threads complete their assigned element ranges, the thread-local sparse matrices are accumulated into the global sparse matrix through a reduction stage following completion of the parallel element assembly. Although this step increases memory consumption in proportion to the number of threads, it substantially improves scalability by eliminating contention associated with concurrent updates to shared sparse matrix entries. 

The element routine has been extended to incorporate density-based topology optimization using the Solid Isotropic Material with Penalization (SIMP) interpolation scheme. Prior to computing the element stiffness matrix, the elemental design variable, $\rho$, is retrieved from the distributed design field and passed to the element routine together with the penalization exponent. Following evaluation of the constitutive response through standard Gaussian quadrature, the element stiffness matrix is penalized according to 

$$
\mathbf{K}_e(\rho_e)=\rho_e^{,p}\mathbf{K}_{e}^{0},  
$$

where $\mathbf{K}_{e}^{0}$ denotes the stiffness matrix of the fully dense material. In contrast, quantities associated with mass and body forces are scaled linearly with the elemental density to preserve physically consistent inertial and gravitational loading. The penalized element stiffness matrix is then assembled into the global sparse matrix using the existing degree-of-freedom mapping and sparse indexing infrastructure of CalculiX. By introducing topology optimization at the elemental level while leaving the sparse assembly algorithm unchanged, the implementation minimizes modifications to the original finite element framework and preserves compatibility with the existing parallel assembly strategy. 


$$
\begin{array}{c}
\text{Finite element} \\
\text{connectivity}
\end{array}
\quad
\xrightarrow{\substack{\text{OpenMP}\\\text{domain partition}}}
\quad
\begin{array}{c}
\text{Thread-local} \\
\text{element loops}
\end{array}
\quad
\xrightarrow{\substack{\text{Gauss integration}\\\text{and constitutive update}}}
\quad
\begin{array}{c}
\text{Local matrices} \\
\mathbf{K}_e,\ \mathbf{f}_e
\end{array}
\quad
\xrightarrow{\mathbf{K}_e=\rho_e^{\,p}\mathbf{K}_e}
\quad
\begin{array}{c}
\text{SIMP-penalized} \\
\text{element stiffness}
\end{array}
\quad
\xrightarrow{\substack{\text{thread-local}\\\text{sparse assembly}}}
\quad
\begin{array}{c}
ad_t,\ au_t
\end{array}
\quad
\xrightarrow{\sum_t(ad_t,au_t)}
\quad
\begin{array}{c}
\text{Global sparse} \\
\text{system}
\end{array}

$$

Following assembly of the global sparse stiffness matrix, the linear equilibrium equations are solved using the Intel Math Kernel Library (MKL) PARDISO sparse direct solver. The thread-local sparse matrix contributions are first reduced into the global diagonal (ad) and off-diagonal (au) arrays together with the corresponding sparse indexing arrays (irow and jq), thereby defining the compressed sparse representation of the structural stiffness matrix. 

The structural right-hand-side vector is simultaneously assembled as the difference between the external and internal force vectors.

The assembled sparse matrix and right-hand-side vector are subsequently passed to the PARDISO wrapper, which performs symbolic analysis and numerical factorization of the sparse stiffness matrix followed by forward and backward substitution to obtain the displacement solution. The wrapper invoke the MKL PARDISO interface using the symmetric sparse matrix representation generated during assembly, eliminating the need for additional matrix reordering or format conversion.  Upon competition of the solve phase, the displacement vector overwrites the right-hand-side array is returned to the linear solution procedure for sensitivity analysis, post-processing. 

