A surrogate model is an appoximate model of a functional output that represents a curce fit to some underlying data. The goal of  asurrogate model is to build a model that is much faster to compute than the original function, but that still retains sufficient accuracy away from know data points. 

When used in optimization, the surrogate might define the full optimization model (the inputs are the design variables and outputs are objective and constraint functions), or the surrogate could be just a component of the overall model. 

SBO is more targeted than the broader field of surrogate modeling. Instead of aiming for a globally accurate surrogate, SBO just needs the surrogate modle to be accurate enough to lead the optimizer to the true optimum. 

In SBO, the surrogate model is usually improved during optimization as needed but can sometimes be constructed beforehand and remain fixed during optimization. Some optimization algorithms interogate both the surrogate model and the original model, an approach tha tis sometimes called surrogate-assisted optimization. 

## When to use a Surrogate Model

One scenario of applicaion is when the original model is computaionally expensive. Surrogate models can be queries with minimal computational cost, but constructing them requies multiple evaluations of the original model. 

Surrogate modeling can be effective in handling noisy models because they create a smooth representation of noisy data. 

Surrogate models are also helpful when we want to understand the design space, that is, how the objective and constraints vary with respect to the design variables. By constructing a continous modle over discrete data, we obtain functional relationships that can be visualized more effectively. 

One potential issue with surrogate models is the curse of dimensionality, which refers to poor scalability with the number of inputs. The larger the number of inputs, the more model evaluations are needed to construct a surrogate model that is accurate enough. 

## SBO process

We first use sampleing methhods to choose the initial points to evaluate the function or conduct experiments. These poitns are sometimes referred to as training data. Next, we build a currogate modle from sampled points. We can then perform optimization by querying the surogate model. 

Based on the results of the optimization, we include additional points in the sample and reconstruct the surrogate (infill). 

We repeat this process until some convergnece criterion or a maximum number of iterations is reached. In some procedures, infill is omited; the surrogate is entirely constrcuted upfron and not subsequently updated. 