For a given spanwise FFD plane ``fixed j`` , it finds a rotation line, computes a twist angle from the DV, and rotates all control points in that spanwise plane about a spanwise axis using Rodrigues's rotation formula. 

This function implements a true geometric trist FFD design variable by rotating all FFD control points in a single spanwise plane about a spanwise axi. After optionally resetting all FFD boxes and confirming that the design variable applues to the current box, it selects a specific spanwise FFD slice (fixed j) and rejects the DV is that slice is constrained. 

It then defines a refernce plane normal t the spanwise direction that computes where a user-defined line segment intersects that plane; this intersection point becomes the origin of rotation. 

The twist axis is the spanwise direction ``(0,1,0)``, and twist angle is derived from the DV value and normalized by a reference length. 

Using Rodrigues rotation formla, the code rotates every control point in that $j-plane$ (looping over all chordwise and i and vertical k indices), converts the rotated positions into displacement vectors, zeroes the motion for any fixed $i$ or $k$ planes, and finally applies the displacement. 

### Movement scheme

The movement scheme here is rotate then substract approach applied at the FFD control-point level. 

For each control point in a chosen spanwise FFD slice, the cde first computes where that point would end up after a rigid rotation about a spanwise axis, then converts that rotated position into a pure translation vector that the FFD system understands. 

Concretely, it does the following:

1) Identifues a rotation axis parallel to the spanwise direction and an origin point where a user-define line intersects a FFD slice
2) Computes a twist angle from the DV value (scaled and normalized by a reference length)
3) For every control pint (i,jk) in that slice, evaluates a Rodrigues rotation formula to get the rotated coordinates $(x', y', z')$  and 
4) Defines the movement as $$ \Delta = (x` - x, y`-y, z`-z)$$
	 which is then passed to ``SetControlPoints``, which applies the FFD lattice. 


### Adaptive rotation point calculation

``getRotationPoint()`` is called before ``SetFFDTwist``. 

This routine is a pre-processing step to build a chordwise reference liine for the wing sampled at the FFD spanwise locations, and then share that info with all MPI ranks so twist DVs can use it. 

This function gathers all wing surface coordinates across all MPI ranks, consolidates them on the master ranks, and then computes a spanwise reference description of the wing aligned with the FFD box. 

Each rank first extracts its local wing marker points, which are gathered to rank 0 using ``MPI_Gather/MPI_Gatherv``.

On the master ranks, the code slices the wing at spanwise locations corresponding to the FFD box's y-control planes, and for each slice it determines the approximate leading edge, trailing edge, chord length, quarter chord x-location, and the z-coordinate at the quarter chord. 



These per-slice quantities are stored in the class member ``chord_array`` as rows of seven values. 

The master rank then broadcasts this array to all other ranks so every process has an identical copy, and sets ``N_out`` to the number of valid spanwise slices.


## Wing tangent and normal vector eval

``getNormalVector()`` summary

This function gathers all wing surface coordinates from every MPI rank, consolidates them on the master rank, and constructs a spanwise reference curve aligned with the FFD box by sampling the wing at the FFD spanwise lattice locations. 

```cpp
// Get the span-wise extent of the FFD bounding box
su2double FFD_ymin = config->GetCoordFFDBox(iFFDBox, 1);
su2double FFD_ymax = config->GetCoordFFDBox(iFFDBox, 7);
unsigned short FFD_ypoints = config->GetDegreeFFDBox(iFFDBox, 1) + 1;

// Uniform spacing that matches the FFD lattice
su2double dy = (FFD_ymax - FFD_ymin) / (FFD_ypoints - 1);

// Loop over all FFD spanwise lattice locations
for (int j = 0; j < FFD_ypoints; j++)

{

	su2double target_y = FFD_ymin + j * dy;
	
	// Sample the wing surface near this FFD y-plane

	su2double max_z = -std::numeric_limits<double>::infinity();
	su2double min_z = std::numeric_limits<double>::infinity();
	
	int max_index = -1;
	
	for (int i = 0; i < total_points; ++i)
	{
		if (std::abs(Y_global[i] - target_y) < 1e-2)
		{
			if (Z_global[i] > max_z) max_z = Z_global[i];
			if (Z_global[i] < min_z) min_z = Z_global[i];
			max_index = i;
		}
}
	if (max_index != -1)
	{
		su2double avg_z = 0.5 * (max_z + min_z);

		Xc[M] = X_global[max_index];

		Yc[M] = Y_global[max_index];

		Zc[M] = avg_z;
		M++;
	}

}
```

At each spanwise station, it identifies a representative mid-thickness point in the $y-z$ plane, then computes a unit tangent along the resulting spanwise curve using finite differences and a corresponding normal direction in the $y-z$ plnae. 

The master rank stores these results in a ``[M x 7]`` array containing the span index, spanwise location, tangent components, and normal components, writes them to a CAV for diagnostics, and broadcast the array to all other ranks so every process has an identical copy. 

Finally, the routine sets ``N_out`` to the number of valid spanwise stations and returns the tangent/normal array for use by subsequent FFD-based deformation routines. 

