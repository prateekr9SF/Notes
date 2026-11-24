The density filtering operation is implemented as a streamed sparse matrix-vector product in which the filter operator is applied directly from binary sparse storage without explicit assembly of the global sparse matrix in memory. The filtered density field is computed according to $$\rho_{phys} = D^{-1}H \rho$$
where $H$ denotes the sparse filter operator assembled from compact distance-based weighting coefficients, and $D$ is a diagonal normalization matrix containing the row-wise filter sums. The normalization coefficients are defined as $$D_{ii}  = \sum{j \in N_i} \omega_{ij}$$
where $N_i$ represents the neighboring element set associated with element $i$. 

To improve scalability for large three-dimensional discretizations, the sparse filter operator is not reconstructed explicitly during the filtering stage. Instead, the sparse triplets corresponding to the row indices, column indices, and weighting coefficients are streamed directly from binary storage. 

The filtering procedure therefore operates on the sparse representation itself rather than on an assembled sparse matrix data structure. The binary files $drow.bin, dcol.bin, dval.bin$ contain the sparse row indices, column indices, and filter weights, receptively, while $dsum.bin$ store the pre-computed row normalization factors. 

The sparse interactions are proceed incrementally in contiguous blocks of size $N_b$, thereby avoiding the memory overhead associated with loading the complete sparse operator into memory. For each sparse interaction pair $(i,j)$, the filtering contribution is evaluated according to  $$\rho_{phys} \leftarrow \rho_{phys} + \omega_{ij} \rho_j$$
where $\rho_j$ denotes the elemental density associated with column index $j$ and $\omega_{i,j}$, is the corresponding filter weight. Following accumulation of all sparse contributions, the filtered density field is normalized using the pre-computed row sums: $$\rho_{phys} = \frac{\rho_{phys_i}}{D_{ii}}$$

thereby enforcing partition-of-unity consistency across the filtering operation.


$$
\begin{array}{c}
\text{Binary filter storage} \\[2mm]
drow,\ dcol,\ dval,\ dsum
\end{array}
\quad
\xrightarrow{\substack{\text{stream block}\\N_b}}
\quad
\begin{array}{c}
\text{Sparse triplets} \\
(i,j,\omega_{ij})
\end{array}
\quad
\xrightarrow{\substack{\text{partition across}\\n_t\ \text{threads}}}
\quad
\begin{array}{c}
\text{Parallel sparse} \\
\text{traversal}
\end{array}
\quad
\xrightarrow{\rho_{phys,i}\mathrel{+}= \omega_{ij}\rho_j}
\quad
\begin{array}{c}
\text{Unnormalized} \\
\text{density field}
\end{array}
\quad
\xrightarrow{\rho_{phys,i}/=D_{ii}}
\quad
\begin{array}{c}
\text{Filtered densities} \\
\rho_{phys}
\end{array}
$$

The filtering procedure is parallelized using POSIX threads. For each streamed block, the sparse triplet range is partitioned across threads, with each thread independently traversing its assigned subset of sparse interactions. Since multiple sparse interactions many contribute simultaneously to the same filtered density entry, row-wise [[Mutex locking]] is employed during the accumulation stage to ensure thread-safe updates. This strategy permits parallel sparse traversal while preserving correctness of the filtered density field. 

The ordering of the computation follows a sequential streaming pattern. Sparse triplets are read contiguously from disk, partitioned across threads, processed locally, and subsequently discarded once the contributions have been accumulated. 

Consequently, the global filter matrix is never explicitly assembled during the filtering stage, substantially reducing peak memory usage for large-scale topology optimization problems. The use of streamed sparse traversal also improves cache locality and minimizes random-access memory overhead during repeated optimization iterations. 

From a computational perspective, the procedure may be interpreted as an out-of-core sparse matrix-vector product operating directly on binary sparse triplet storage. This approach enables efficient application of the density filter for topology optimization problems involving several million finite elements and sparse interactions while avoiding the memory limitations associated with conventional sparse matrix assembly techniques. 




