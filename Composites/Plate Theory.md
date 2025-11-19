Composite laminates are formed by stacking layers of different composite materials and/or fiber orientation.

By construction, composite laminates have their planar dimensions one of two orders of magnitude larger than their thickness.

Often laminates are used in applications that require membrane and bending strength. Hence, composite laminates are treated as plate elements. 

There two commonly used laminate plate theories, namely the classical plate theory and the first-order shear deformation plate theory. 

## Classification of structural theories

Analyses of composites plates in the past have been based on one of the following approaches:

	Equivalent single-layer theories (2-D)
		a) Classical laminated plate theory
		b) Shear deformation laminated plate theories
		
	 Three-dimensional elasticity theory (3-D)
		 a) Traditional 3-D elasticit formulations
		 b) Layerwise theories
		 
	 Multiple model methods (2D and 3D)


The equivalent single layer (ESL) plate theories are derived from the 3-D elasticity theory by making suitable assumptions concerning the kinematics of deformation or the stress state through the thickness of the laminate

These assumptions allow the reduction of a 3-D problem to a 2-D problem. 

In the three-dimensional elasticity theory or in a layer-wise theory, each layer is modeled as a 3-D solid. Classical plate theory and the first-order shear deformation plate theory as applied to laminated plates approximate the 3D elastic behavior in two-dimension. 



## An overview of Laminated Plate Theories

The equivalent single layer laminated plate theories are those in which a heterogeneous laminated plate is treated as a statically equivalent single layer having a complex constitutive behavior-> reducing the 3D continuum problem to a 2D problem. 

The equivalent single-layer theories are developed by assuming the form of the displacement field or stress field as a linear combination of unknown functions and the thickness constraint (refs 1-13):

$$ \phi_i(x,y,z,t) = \sum_{j=0}^{N} (z)^j \phi_i^j(x,y,t) $$

where $\phi_i$ is the $i^{th}$ component of the displacement or stress, (x,y) the in-plane coordinates, z the thickness coordinate, t the time and $\phi_i^j$ are functions to be determined. 

When $\phi_i$ are displacements, then the equations governing $\phi_i^j$ are determined by the principle of virtual displacements (or its dynamic version when time dependency is to be included) 

The simplest ESL laminated plate theory is the [[Classical Laminated Plate Theory]] (see refs 15-20), which is an extension of the Kirchhoff (classical) plate theory to laminated composite plates, and is based on the displacement field:
$$ u(x,y,z,t) = u_0(x,y,t) - z \frac{\partial w_0}{\partial x} $$
$$ v(x,y,z,t) = v_0(x,y,t) - z \frac{\partial w_0}{\partial y} $$
$$ w(x,y,z,t) = w_0(x,y,t) $$

where $(u_0, v_0, w_0)$ are the displacement components along the $(x,y,z)$ coordinate directions, respectively, of a point on the mid plane (i.e, z = 0).

The displacement field above implies that straight lines normal to the $xy$-plane before deformation remain straight and normal to the mid surface after deformation. 

The Kirchoff assumption amounts to neglecting both transverse shear and transverse normal effects, i.e., deformation is due entirely to bending and in-plane stretching. 

## Pros and cons of Equivalent Single Layer Theories

The ESL models often provide a sufficiently accurate description of global response for thin to moderately thick laminates-> gross deflections, critical buckling loafs and fundamental vibrational frequencies and associated mode shapes. 

Of the ESP theories, the FSTD with transverse extensibility appears to provide the best compromise of solution accuracy, economy, and simplicity.

However, the ESL models ahve limitations that prevent them from being used to solve the whole spectrum of composite laminate problems. 

First, the accuracy of the global response predicted by the ESL models deteriorates as the laminate becomes thicker. 

Second, the ESP models are often incapable of accuratelly describing the state of stress and strain at the ply level near geometric and materail discontinuities or near rgions of intense loading-> the areas where accurate stresses are needed the most. 

In such cases, 3D thoeries or multiple model approaches are required. 