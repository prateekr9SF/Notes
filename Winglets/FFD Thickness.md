This function applies a single FFD thickness design variable by symmetrically displacing a pair of FFD control points in the vertical direction at a specified chord-wise location ``(i,j)`` within an FFD box. 

```cpp
/* Extract target FFD indices from the design variable */
index[0] = SU2_TYPE::Int(config->GetParamDV(iDV, 1)); // i-index (chordwise)
index[1] = SU2_TYPE::Int(config->GetParamDV(iDV, 2)); // j-index (spanwise)
index[2] = kIndex;                                   // k-index (vertical: 0 or 1)
```

After optionally resetting all FFD boxes to their original configurations, it verifies that the design variable belongs to the current FFD box and that the targeted $i-,j-$, and $k-$planes are not fixed. 

The deformation amplitude is computed as ``A = GetDV_Value(iDV) x Scale``, and the movement vector is defined as: $$ \Delta x = (0,0, \pm A)$$, with the lower control point $(k = 0)$ displaced by $-A$ and the upper control point $(k = 1)$ displaced my $+A$. 

This equal and opposite motion increases or decreases the local thickness while preserving the mod-surface position, and the function returns ``true`` if the deformation is successfully applied to the FFD box. 

