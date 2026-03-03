
The following correspond to surface movements on the mesh and the details can be found in CSurfaceMovement.cpp

## FFD Control point

This key calls SetFFDCPChange(). 

This function takes one FFD design variable and applies it to a specific FFD box by translating selected FFD control points, after first resetting all boxes to their original (undeformed) state. 

It first checks whether the design variable's FFD tag matches the current box; if not, it exits. If it matches, the function computes a 3D movement vector wither from a scalar DV amplitude times a prescribed direction or directly from a three-component DV value.

The DV parameters then specify which control point indices $(i, j, k)$ are affected, where any index is set to $-1$ acts a wildcard meaning all indices in that direction, allowing the DV to move a single control point, an entire line, or a whole plain of control points. 

Before applying any motion, the code enforces geometric constraints by rejecting DVs that would move control points lying on fixed $i,j,k$ planes of the FFD box. 

Finally, it loops over the appropriate index ranges implied by the wildcards and applies the same displacement vector to each eligible control point via '''SetControlPoints'''. 

### Movement scheme

The movement vector in this code is the 3-component translation $$m = (\Delta x, \Delta y, \Delta z)$$ that gets applied to each selected FFD control point, and it can be defined in two distinct ways:

1) If the DV has one value $GetnDV-Value(iDV)==1$, then the DV represents a scalar amplitude, not a full vector. In that case, the actual movement direction is stored i the DV parameters $ParamDV(iDV,4..6)$, which form a direction vector (dx, dy, dz). The code multiplies this direction by the DV value and by the global relaxation factor, so the final movement becomes $$ (\Delta x, \Delta y, \Delta z) = DV-value \times relax factor \times (d_x, d_y, d_z)$$
    This is useful when you want many control points to move in a fixed direction, normal to a surface but with a single design variable controlling the magnitude. 
2)  If the DV has three values $ $GetnDV-Value(iDV) > 1$, then the DV directly stores the movement components, and the code simply sets $$ (\Delta x, \Delta y, \Delta z) = (DV_x, DV_y, DV_z)$$
	with no additional changes to directional scaling. In both cases, once this movement vector is computed, it is passed unchanged to SetControlPoints, meaning every control point selected by the wildcard logic, receives the same translational displacement. 

### Wildcard condition

The wildcard is not a special symbol or flag inside the FFD box itself, it is encoded entirely by how the design variable parameters are written in the config and then interpreted here. Specifically, the wildcard is the integer value $-1$ assigned to one (or more) of the FFD control-point indices $I, J, K$ stored in $ParamDV(iDV, 1..3)$ . When the code reads these parameters, any index that equals $-1$ is treated as free in that direction, meaning loop over all control points in that index direction instead of targeting a single index. 

The logic is implemented explicitly through $if$ statements. For example, $I = -1, J\neq -1, K \neq -1)$ triggers a loop over all $i$ indices wile holding $(J,K)$
 fixed (moving entire i-line of control points). 

If $(I = -1, J = -1, K \neq 1)$, triggers nested loops over $i$ and $j$ , thus moving a whole $i_-j$ plane at fixed $k$. 

For a local twist definition about an arbitrary point, we have the wildcard setting $$(I = -1, J \neq 1, K \neq 1)$$

[[FFD twist]]

[[FFD taper]]

[[FFD Camber]]

[[FFD Thickness]]

[[FFD Rotation]]



## Adaptive FFD
