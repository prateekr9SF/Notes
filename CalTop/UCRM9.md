Because the CRM was originally developed for validating various CFD tools, the wing geometry was designed to match the deflected wing shape under nominal 1g cruise condition. This is ideal from the viewpoint of aerodynamic analysis because it eliminates the need to find the aeroelastically tailored deformed shape. 

When optimizing aerodynamic shape while considering multiple flight conditions, the use of a single rigid shape is no longer appropriate, because different flight conditions yield different wing shapes. Thus, even for a purely aerodynamic analysis, aeroelastic effects need to be considered. 

Although numerical optimization offers promising results for aerodynamic wing design, it is not without drawbacks . To capture the inherent coupling between the structural response and the aerodynamics of the wing under various flight conditions, a multidisciplinary design optimization approach and aeroelastic model are required. 

A number of efforts have already used higher-fidelity static [[aerostructural]] optimization that features RANS-based CFD solvers coupled with a finite-element method solver using the model with AR 9 that we develop in this work: UCRM-9. 

Due to a continual push for increased aircraft efficiency and reduction in fuel burn, interest has also been growing in developing high AR wings without a disproportionate weight penalty through the use of future technologies such as tow-steered composites and additively manufactured wing box composites. 

Because of the growing interest in aerostructural analysis and optimization via the CRM and future high-AR wing designs, the goal of the present work is to develop two aerostructural benchmark geometries: 

1) An AR 9 wing based on the CRM (uCRM-9)
2) A higher AR-variant (uCR-13.5)


Because these models are used for aerostructural analysis, the 1g *built-in* deflections become problematic and we must instead define the jig (undeflected) shape. The goal of these models is to provide a useful benchmark for aeroelastic studies. 

### uCRM-9 definition

For both uCR-9 and uCRM-13.5, we only model the structure of the wingbox. We design the uCRM-9 model with a jig shape and structure that deforms into the shape of the original outer mould line of the CRM model at a nominal cruise condition. 

The procedure used to accomplish this can be summarized as follows:

	First, we fefine a wingbox layout based on a similar aircraft and size the structure by using reprentative aerodynamic load. 
	Next, we apply an inverse design procedure that iteratively removes the deflection from the OML and wingbox geometry and updates structrual sizing to ensure that the aeroelastically deflected shape matche the nominal deflection profile of the CRM. 


As a first stage of the uCRM-9 design process, we define a realistic wingobx layout. We based our layout on publicly available cutway drawings of the Boeing 777-200ER aircraft because this aircraft is the most similar to the CRM interms of size and performance. 

We generated the wingbox for the CRM by using the the same properties (fron spar location, rib spacing etc,) and structural layout of the Boeing 777 wingbox. Due to the differences in sweep and span, we could not use the Boeing 777 wingbox layout directly in the CRM planform. 

The CRM wingbox is composed of an upper and lower skin, two spars, 49 ribs, and an engine mount panel. The leading edge spar is straight, except for a kink a the wing-boy junction, whereas the trailing edge spar features an additional kink at the Yehudi break. 