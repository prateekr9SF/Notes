A NURBS curve is basically a weighted average of control points, where the weights and blending function determine how much each control point pulls the curve. 

Each control point $P_i$ exerts a gravitational pull on the curve. The strength of that ull is governed by a smooth blending function $N_{i,p}(u)$ and a weight $w_i$

A NURBS curve of degree $p$ is written as:

$$ C(u) = \frac{\sum_{i = 0}^n N_{i,p}(u) w_i P_i}{\sum_{i=0}^n N_{i,p}(u) w_i}$$
where $P_i$ control points handle the shape of the curve
$w_ii$ are the weighs that determine how strongly each control point influences the curve
$N_{i,p}(u)$ are the B-spline function of degree p
$u$ is the curve parameter which ranges over a knot vector. 

The knot vector $$U = [u_0, u_1,..., u_{n+p+1}]$$
controls where and how each basis function $N_{i,p}(u)$ starts and ends.  Two variants exist:
	1). Uniform: Knots equally spaced $\rightarrow$ smooth, even influence
	2). Non-uniform: knots closer together $\rightarrow$ local control and corners
hence the term $Non-Uniform$ in NURBS

Unlike pure B-splines, NURBS are rational because of the divison by a weighted sum. The rational term allows NURBS to represent exact conic sections like circles, ellipses, parabolas, something ordinary polynomials cannot. 

A NURBS surface is just a tensor product of two NURBS curves:

		$$S(u,v) = \frac{\sum_{i=0}^n \sum_{j = 0}^m N_{i,p}(u) M_{j,q}(v) w_{ij} P_{ij}  }{\sum_{i=0}^n \sum_{j = 0}^m N_{i,p}(u) M_{j,q}(v) w_{ij}} $$

which results in a smooth, flexible aircraft wing. 

Some of the key features that make NURBS so powerful are:

1. Exact geometry: circles, cylinders, and tori are represented exactly
2. Local control: moving one control point changes only a local region
3. Continuity control: you can easily ensure $C^0$, $C^1$ and $C^2$ smoothness. 
4. Scalable: extend naturally to 3D surfaces and solids. 