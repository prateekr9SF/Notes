## Authors

Nimeesha Kuntawale, Jason Hicken and David Zingg


## Central idea

The paper investigates high-fidelity, adjoint-based aerodynmaic shape optimization of a small 10-passenger blended wing body aircraft operating at transonic cruise conditions. 

The authors investigate the relative benefits of planform optimization with fixed airfoil sections and aerodynamic shape optimization with increased geometric flexibility. 

The central finding is that the optimal spanwise lift distribution for a transonic BWB depends on the relative contributions of induced and wave drag.

When shocks cannot be eliminated through planform modifications alone, a hybrid triangular-elliptical lift distribution is preferable. When airfoil section optimization largely eliminates wave drag, the optimal lift distribution approaches an elliptical distribution. 

- Fixed AoA planform: 32.5% drag reduction
- Free AoA planform: 38^ drag reduction
- Section optimization: 51.7% drag reduction

## Research objectives

The authors envision a three-stage research program:
- Inviscid aerodynamic shape optimization focusing on cruise conditions. 
- RANS-based aerodynamic shape optimization incorporating low-speed requirements. 
- MDO incorporating structural and handling considerations. 

This paper addresses the first stage. The intention is to explore the aerodynamic design space without multidisciplinary restrictions and establish an aerodynamically optimized geometry that can subsequently serve as the starting point for MDO. 

## Reference aircraft and flight conditions

Unlike many BWB studies focusing on large commercial transport aircraft, this paper investigates a relatively small, long-range aircraft. 

The relatively low aspect ratio and thick internal volume polyhedron representing the minimum space required for passengers, crew, luggage, lavatories, and galleys. 

Fig. 1 on page 3 illustrates this internal volume envelope within the BWB geometry. The evelope subsequently determines the minimum chord and thickness constraints imposed during optimization. 

## Geometry parameterization

The BWB geometry is initially defined using five spanwise airfoil sections. Cubic B-spline curves represent the airfoil profiles, while B-spline surface patches represent the complete aerodynamic geometry. 

The parameterization permits modifications to:

- Chord length and taper
- Spanwise section locations
- Leading edge sweep Twist
- Dihedral and 
- Local airfoil section geometry. 

For the optimization studies presented, the geometry is divided into two principal regions:
- The main body
- The outer wing

Instead of directly solving the mesh deformation equations for every CFD mesh node, the linear-elasticity equations are applied to the B-spline volume control points. The CFD mesh is subsequently regenerated algebraically. 

The authors report comparable mesh orthogonality distributions for the two approaches. 

For the planform optimizations, the airfoil sections are scaled version of two modified SC(2)-0414 supercritical airfoils. Only the trailing edge of the main body is permitted to move, while the linear sweep and twist constraints are imposed on the outer wing. 

For the section optimization, the chord-wise and vertical coordinates of the B-spline control points are released providing considerably greater geometric flexibility. The spanwise coordinates remain fixed. 

## Principal scientific contribution

The most important contribution of the this paper is the demonstration that the optimal spanwise lift distribution of a transonic BWB aircraft is strongly dependent on the geometric freedom available to the aerodynamic optimizer. 

Three principal conclusions emerge:
- Planform optimization alone can substantially reduce transonic drag, even with fixed airfoil sections, span and planform area. 
- Increasing geometric flexibility through airfoil section optimization provides additional opportunities for wave drag elimination.
- Elliptical spanwise loading becomes increasingly desirable as wave drag is eliminated, whereas a hybrid triangular-elliptical distribution can be preferable when appreciable wave drag remains. 

The optimal spanload is therefore not independent of the airfoil section design. Both must be considered simultaneously when minimizing transonic drag. 