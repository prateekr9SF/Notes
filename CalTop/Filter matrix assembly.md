The assembly of the filter matrix is performed using an element-wise neighborhood search over the finite element mesh. First, the geometric centroid of each element is computed from the nodal coordinates associated with the discretization. Subsequently, for every source element $i$, the distances to all candidate neighboring elements $j$ are evaluated to determined whether the interactions falls within the prescribed filter radius. Whereever the distance criterion is satisfied, the coresponding sparse matrix conttributon is generated and stored as a triplet consisting of the row index, column index, and weighing coefficient $\omega_i$. The resulting sparse structure therefore represents a compact graph connectivity operator over the finite element mesh. 

To improve computational scalbility for large-scale three-dimensional problems, the assembly procedure is parallelized using POSIX threads. The global element domain is partitioned into contiguous ranges, with each thread assigned an independent subset of source elements. Each thread performes the neighborhod search and sparse triplet construction locally without requiring syncronization during the assembly stage. 

Rather than assembling the global sparse filter matrix directly in shared memory, each thread writes its contribution to independent thread-local binary shard files. These shard files contain row indices, column indices, weighing coefficients, row normalization terms, and local non-zero counts associated with the thread-specific partition. 

The use of thread-local shards avoids race conditions and eliminates the need for [[Mutex locking]] or [[Atomic operations]] during sparse matrix generation. This method substantially reduces synchronization overhead and improves memory locality during the neighborhood search procedure. Since the number of neighboring interactions may become extremely large for fine three-dimensional meshes, direct global assembly of the sparse matrix would otherwise introduce significant memory contention and degraded parallel efficiency. 

Following the completion of the threaded assembly stage, the thread-local files are merged sequentially into the final global sparse representation of the filter operator. The merged structure consists of binary arrays containing the sparse row indices, column indices and weighing coefficients, together with auxiliary arrays storing the row-wise normalization factors and the number of non-zero interactions associated with each element. The normalization factors are subsequently used during the filter applications stage to enforce partition-of-unity consistency across the weighted averaging operation. 

The ordering of the computation is organized to maximize cache locality and streaming efficiency during matrix construction. For each source element $i$, neighboring interactions are computed and immediately written to the local shard files in sequential order. Consequently, the sparse filter structure is generated in a streaming fashion without requiring dynamic reallocation of large in-memory sparse containters. This approach significanlty reduces memeory overhead and enables efficient handling of topology optimization problems containing several million finite elements and sparse interactions. 

In addition, passive regions may be selectively excluded from the neighborhood averaging operation. For prescribed non-design regions, such as outer mold line surfaces or protected structural interfaces, the filtering procedure is modified by introducing self-weighted diagonal entries while suppressing neighboring interactions with active design regions. This treatment preserves the imposed density constraints while maintaining the sparsity structure and computational efficiency of the filtering operator. 

The resulting implementation provides a scalable and memory-efficient framework for sparse density filter construction in large-scale topology optimization of linear elastic solids. The use of thread-local sparse shards, sequential streaming assembly, and compact-support neighborhood interactions enables efficient execution on shared-memory parallel architectures while avoiding memory limitations associated with explicit global sparse matrix assembly. 

$$
\begin{array}{c}
\text{Finite element mesh} \\[2mm]
\{\mathbf{x}_e\}_{e=1}^{n_e}
\end{array}
\quad
\xrightarrow{\text{centroid computation}}
\quad
\begin{array}{c}
\text{Element centroids} \\
\{\mathbf{c}_e\}_{e=1}^{n_e}
\end{array}
\quad
\xrightarrow{\substack{\text{parallel neighborhood search}\\ d_{ij}\le r_{\min}}}
\quad
\begin{array}{c}
\text{Thread-local shards} \\
\mathcal{S}_1,\mathcal{S}_2,\ldots,\mathcal{S}_{n_t}
\end{array}
\quad
\xrightarrow{\text{merge}}
\quad
\begin{array}{c}
\text{Sparse filter operator} \\
\mathbf{H}
\end{array}
$$

where each thread-local shard can be defined as $$\mathcal{S}_k = {(i,j, \omega_{ij}, s_i, n_i)} : i \in \mathcal{E}_k, d_{ij} \leq r_{min}$$
with $$\omega_{ij} = r_{min} - d_{ij}$$
$$s_i = \sum_{j \in N_i} \omega_{ij}$$
$$n_i = |N_i|$$
