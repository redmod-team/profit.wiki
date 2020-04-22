## Mission statement

_Make life easier for anyone who wants to study and capture parametric dependencies in data._

In particular this means

* Explore data
* Quantify uncertainties
* Construct surrogate models
* Find representation in reduced dimensionality

While the main scope are data from simulation codes, one may fit any input-output relation.

## Key technical features

* Python API that hides complexity per default but allows tuning for experts
* Browser-based UI for exploration, visualization and use by non-programmers
* Template engine for starting simulation runs

## Backend codes

* ChaosPy for polynomial regression and PCE
* GPFlow for Gaussian process regression
* Tensorflow, possibly JAX/FLAX for optimization and artificial neural networks 

## Related methods

* [Response surface modeling](https://en.wikipedia.org/wiki/Response_surface_methodology), i.e. fitting surface through to represent smooth input-output relations in scattered data
* Factor analysis, principal component analysis, singular value decomposition: dimensionality reduction by linear combination of most important variables. Works only for linear relations.

## Scope

* Low to medium number of input parameters (1-20 = dimension of input parameter space)