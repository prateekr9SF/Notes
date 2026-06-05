The density filtering procedure described in [[Filter matrix on Density]] is extended to the sentivity evaluation stage through a streamed sparse transpose filtering operation applied directly to the adjoint sensitivity field. Rather than explicitly reconstructing the global filter matrix in memory, the sparse interactions stored in binary triplet form are streamed sequentially from disk and immediately applied to the elemental sensitivity vector.  The resultign formualtion evaluates the sensitivities with repect to the unfiltered design varianles according to $$\frac{\partial f}{\partial \rho_i} = \sum_j \frac{H_{ji}}{\sum_k H_{jk}} \frac{\partial f}{\partial \rho_j}$$

where $H_{ji}$ denotes the sparse filter weight associated with the interaction between elements $j$ and $i$, and $$\frac{\partial f}{\partial \rho_{phys_j}}$$ represents the sensitivity of the objective function with respect to the filtered density variable. The normalization term corresponds to the precomputed row-wise filter sum associated with the donor element $j$. 

Consistent with the density filtering implementation, the sparse interactions are stored using the binary triplet arrays $drow.bin,dcol.bin, dval.bin$, while the normalization coefficients are obtained from $dsum.bin$. 

During the filtering stage, the sparse triplets are processed incrementally in contiguous blocks of size $B_b$, thereby avoiding explicit asembly of the global sparse transpose operator. 

The sensitivity filtering procesure followws the same streamed traversal strategy used during density filtering. Sparse triplets are read sequentialy from disk, partitioend acorss threads, processed locally, and discarded once the corresponding sensitivity contributions have been accumulated. Consequently, the transpose filtering operation is performed entirely out-of-core without recosntructing the global sparse amtrix in memory. 

