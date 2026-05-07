As described earlier, a multidisciplinary analysis, or MDA, is achoeved when the coupled system is satisfied. We say that an MDA has been completed when the values of all the variables do not change upon execution of all mappings without regard to order. 

MDA can be very costly because solving the coupled problem usually involves repeatedly executing the single discipline analysis codes in an iterative process. 

Once way to avoid some of this cost is not to require feasibility until convernece to optimality. However, there will be approaches in which we will require partial feasibility for some very good reasons. 

The point of this section is to express the notions of feasibility needed later by using the framework provided in the previous section. 

We say that  a single discipline analysis has been caried out for  aparticular $D_i$ when $$W_i(X_D, M_i, U_i) = 0 $$ we have asingle discipline feasibility for discipline $i$. Note that we do not use the semicolon to separate the arguments when $W_i$ is viewed as a system of equations that are satisfied when particular values are specified for the arguments. 

The design variables $X_D$ are fixed for a multidisciplinary analysis but, of course, they vary for a multidisciplinary optimization. 

Likewise, using the residual form, we say that we have individual discipline feasibility (IDF) when $$W(X_D, M, U) = 0$$
. The above equation states that individaul discipline feasibility implies that every discipline has single discipline feasibility. 

We emphasize this subtle definition: individual discipline feasibility means that each and every discipline is independentle feasible. It is a result of use of surrogates for the interdisciplianry variables that single disciplines may be independently feasible without having multidisciplinary feasibility. 

We have multidisciplianry feasibility, of MDF, when in addition to individaul disciplianry feasibility, the interdisciplinary variables match.  In the residual form, we have: $$ W(X_D, M, U) = 0$$ and $$ M = G(X_D, U)$$
More clearly, in the aeroealstic example, the residual form is $$ W_1(X_D, M_{12}, U_1) = 0$$
and $$ W_2(X_D, M_{21}, U_2) = 0$$
To reiterate, the difference between individual discipline feasibility and multidisciplinary feasibility is the matching of interdisciplinary input and output variables to reflect equilibrium. 

Since traditional single discipline optimization is just optimization under the constraints for one discipline, $M = G(X_D, U)$ is the constraint that distinguishes both MDA and MDO from their single discipline counterparts. 

In some applications, it may be expedient always to enforce equilibrium between specified pairs of disciplines $D_i$, $D_j$. 

We model this case by coalescing the pair into a single composite discipline. The term tight coupling is sometimes used to describe the coalescence at the equation level, in which two disciplines $D_i$ and $D_j$ are conjured to produce a single analysis code that simultaneously solves the above two residuals. 
