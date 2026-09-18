
This paper, **Collaborative HIRENASD Analyses to Eliminate Variations in Computational Results** by Chwalowski et al., is a post AePW investigation aimed at understanding why different CFD/aeroelastic solvers produced different predictions for the same HIRENASD experiment.  Rather than introducing another HIRENASD simulation, the authors deliberately removed several sources of analyst-to-analyst variability by having four independent CFD solvers: TAU, Edge, Fluent, and FUN3D-use a common grid family, the same Spalart-Allmaras turbulence model, consistent structural information, and common post-precessing procedures. 

## HIRENASD test conditions

The ETW campaign covered Reynolds numbers from 7 million to 73 million, dynamic pressures up to 130 $kPa$, and Mach numbers from 0.70 to 0.88. Dynamic experiments excited the wing wear near its first bending $\sim 27 Hz$ , second bending $\sim 79 Hz$ , and first torsion $\sim 265 Hz$ natural frequencies. For this particular paper, however, the principal comparison is $Mach:0.80$, $Re: 7 \times 10^6$ and $\alpha:1.5^\circ$, corresponding to ETW Test 159.  


## Why this study was performed

A major issue identified following AePW was that participants were not simply comparing different CFD solvers. Most teams generated their won meshes, selected their own turbulence models, made their own decisions about the number of structural modes included in the aeroelastic coupling, and independently processed their unsteady solutions to obtain pressure frequency-response function. Consequently, differences in the AepW database represented a mixture of solver differences and differences introduced by modeling and post-processing choices. 

This study therefore standardized these factors. The four solvers used a common CFD mesh family and the Spalart-Allmaras turbulence model. For model structural solvers, 30 structural models were used, and common post-procesing was employed for the dynamic results. Importantly, the authors do not isolate the effect of each standardization individual; they evaluate their combined effect. 

## Structural and aeroelastic modeling

The HIRENASD structural model was a detailed MSC NASTRAN FEM containing more than 200,000 solid hexahedral elements in the wing alone. The model incorporated instrumentation masses and improved representations of structural connections. The first 30 structrual modes were extracted and used for the aeroelastic calculations. The FEM surface was also projected onto the aerodynamic outer mold line to improve consistency between the structraul and aerodynamic representations. 

TAU, Edge, and FUN3D employed modal structrual coupling. To remove another potenatial source of disagreement, the same modes interpoalted onto the aerodynamic surface at DLR were supplied to these solvers. Figs 2 on page 10 is particulalry useful: it shown both detailed HIRENASD FEM and the second bending mode mapped onto the CFD surface, illustrating the structrual-to-aerodynamic coupling used in the study. 


TAUS;s formualtion is described particulalry clearly. Structrual deformation is represented through a model basis: $$u_s = \Phi_s q$$
and aerodynamic forces are projected into modal coordinates. A coupling matrix based on radial basis functions using a thin-plate-spline transfers information between the aerodynamic and structural representations Static aeroelastic equilibrium is obtained iteratively, with relaxation available during the initial coupling iterations. 

Fluent different somewhat: Fluent and ANSYS Mechanical were coupled sequentially, aerodyanmic loads were conservatively mapped to the structured grid, and RBF-Morph was used to defor the CFD grid according to structural displacement. 

## Common grid study

One of the most important aspects of this paper is its controlled grid study. The authors generated a common hybrid mesh family containing hexahedra, prisms/wedges, tetrahedra, and pyramids. Particular attention was given to the wing-fuselage junction, blunt trailing edge, wing tip, and especially upper-surface resolution of the transonic shock. 

|Grid|Nodes|Elements|
|---|--:|--:|
|Coarse|1.034 million|1.531 million|
|Medium|2.449 million|4.003 million|
|Fine|7.206 million|13.170 million|

## Static aeroelastic results

The central result is that standardizing the analysis substantial reduced solver-to-solver scatter. Fig. 4 on page 14 compares the static aeroelastic lift, drag, and pitching-moment coefficients. The original AePW submission exhibit appreciable scatter, whereas the post-workshop TAU, Edge, Fluent, and FUN3D solutions form much tighter groups and generally converge in similar directions as the grid is refined. 

The same behavior appears is in the pressure distributions. Figs. 5 and 6 on pages 15-16 compare $C_P$ at all seven HIRENASD measurement stations. The common-grid solutions from the four CFD codes lie considerably closer together than the original AePW submissions. However, agreement among CFD solvers does not imply agreement with the experiment. None of the solvers reproduces the experimental pressure distributions perfectly. 

The most important discrepancy occurs around the upper-surface transonic shock. Fig. 7 on page 17 makes this especialy clear at Station 4. Medium-and fine-grid results cluster relatively tightly and reprodice the experimental shock shape better than the coarse-grid solutions, but appreciable disagreement with the experiment remains in the shock region. 

Static aeroelastic deformation also ha a noticeable aerodynamic effect. For example, on the fine grid TAU predicts $$ C_L: 0.35421 \rightarrow 0.33671$$
between the rigid and static-aeroelastic configurations. Similar reductions occur for Fluent, Edge, and FUN3D. Thus, allowing the HIRENASD wing to deform changes the aerodynamic loading enough that the rigid and aeroelastic configurations cannot simply be treated interchangeably. 


## Main takeaway

Making the computational setup consistent makes the CFD solvers agree much better with each other, but it does not necessarily make CFD agree better with the experiment. 

Using a common grid, common turbulence model, consistent structural modes, and common post-processing substantially reduced the spread in aerodynamic coefficients, $C_p$, and dynamic FRFs relative to the original AePW database.  However, the resulting predictions were not significantly closer to the HIRENASD experimental measurements. The authors therefore identify further spatial and temporal refinement and uncertainty quantification as necessary next steps. 

This paper is especially useful because it establishes that solver-to-solver agreement alone is not sufficient evidence of aeroelastic validation. It also identifies the shock region, grid resolution, fluid-structure mapping, and post-processing consistency as particularly important considerations when comparing a computational static-aeroelastic solution against HIRENASD experimental data. 

