Historically, many two-equation models ahve been proposed. In most of these, $k$ is taken as one of the variables, but there are diverse choices for the second. 

For homogeneous turbulence, the choice of the second variable is immaterail, since there is an exact correspondance among the various equations, and their forms are essentially the same. 

For inhomogeneous flows, the difference lies in the diffusion term. 

The second most widely used two-equation model is the $k-\omega$ model that has been developed for over 20 years by Wilcox and others. In this model, the expression for $\nu_T$ and the $k$ equation are the same as that of the [[K-Epsilon]] model. 

The difference lies in the use of the following equation, solved for $\omega$: $$\frac{\tilde{D}\omega}{\tilde{D}t} = \nabla \cdot \bigg( \frac{\nu_t}{\sigma_\omega} \nabla \omega \bigg) + C_{\omega 1} + \frac{\mathcal{P}\omega}{k} - C_{\omega 2} \omega^2$$

As described in detail by Wilcox 1993, for boundary layer flows, the $k-\omega$ model is superior in both its treatment of the viscous near-wall region, and in its accounting of non-turbulent free-stream pressure gradients.  

However, the treatment of non-turbulent freestream boundaries is problematic: a non-zero (non-physical boundary condition) on $\omega$ is required, and the calculated flow is sensitive to the value specified. 

Menter 1994 proposed a two-equation model designed to yield the best behavior of the $k-\epsilon$ and $k-\omega$ models. It is written as a non-standard $k-\omega$ model, with the $\omega$ equation of the form: $$\frac{\tilde{D}\omega}{\tilde{D}t} = \nabla \cdot \bigg( \frac{\nu_t}{\sigma_\omega} \nabla \omega \bigg) + (C_{\omega 1}-1) + \frac{\mathcal{P}\omega}{k} - (C_{\omega 2}-1) \omega^2 + \frac{2\nu_T}{\sigma_{\omega}k}\nabla \omega \cdot \nabla k$$
but with the final term multiplied with a *blending function*. 

Close to the walls, the blending function is zero, thus leading to the standard $\omega$ equation., whereas remote from the walls, the blending function is unity, corresponding to the standard $\epsilon$ equation. 

