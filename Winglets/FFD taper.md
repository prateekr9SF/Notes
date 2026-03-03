This is a taper design-variable handler. It moves exactly two FFD control points in the box interpreted as LE and TE for a given $(i,j)$ section to create or at least enable a chord taper/change at that spanwise station. 

![[Screenshot 2026-01-26 at 7.29.45 PM.png]]

This function implements an FFD taper-style design variable by moving two specific control points in a given FFD box - interpreted as the two $end$ points of a local section (labeled in the code as the leading and trailing edge). 

After optional resetting all FFD boxes to their original control points, it checks whether the design variable's FFD tag matches the current box and then verifies that neither of the two control points to be moved lies on a fixed $u,j$ or $k$ plane. 

If the move is allowed, it computes a scalar deformation amplitude from the DV value and the gloval relaxation factor and applies a purely chord-wise displacement (non-zero x-component, zero y and z  to both control points). By updating these paired control points consistently, the routine enables section-wise chord or taper modifications through the FFD lattice, with the exact geometric effect depending on how those two points are position in the box and how displacement is defined. 

### Movement scheme

In FFD taper routine, the movement is applied directly to two specific FFD control points for a given design variable. After confirming the DV belongs to theis FFD box and that the target points are not on any fixed planes, the code loops over $kIndex = 0$ and $kIndex = 1$. For each $kindex$, it computes a scalar amplitude:

``` cpp
Ampl = config-> getDV_Value(iDV) * Scale
```

where ``scale`` is the global relaxation factor. It then sets the control-point indices as

```cpp
index[0] = ParamDV(iDV, 1);  //fixed i index
index[1] = Param(iDV, 2);    // fixed j index 
index[2] = kIndex;           // 0 or 1 -> two ends of FFD box y = const face
```

and builds a movement vector:

```cpp
movement[1] = 0.0;
movement[2] = 0.0;
movement[0] = Ampl; // same for kIndex = 0 and 1
```

There is no motion in y or z, and both selected control points are shifted purely in the x-direction by the same amount ``Ampl``. Finally, the displacement is applied via

```cpp
FFDBox->SetControlPoints(index, movement);
```

which updates the control point at ``(i,j,kIndex)`` by adding this ``(dx, dy, dz)`` translation. Because the loop runs for ```kIndex = 0``` and ``1`` , the DV moves a pair of opposing points in the same chord wise direction, creating a section-wise chord/taper modification encoded in the FFD lattice. 

