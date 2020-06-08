Goal: Permit multi-output-GPs and derivative/integral observations.

1) Think about clear conceptual way to define possibly correlated multiple outputs with generic matrix-valued kernels
2) See if GPy supports enough features or if own implementation is needed. Own implementation of derivative observation would use sympy and code generation (Fortran, Cython) and possibly pyccel.
3) Add also support for integrating kernels (inverse linear operator), such that derivatives are represented by a given kernel, but data are observed for the integrated kernel.

GPFlow looked promising, but is too limited in its multi-output capabilities right now, and much too limited on big data. As we are switching to GPyTorch now, this can be used for conceptual reference, but not be implemented in GPFlow directly.

### References

* https://github.com/robert-richardson/GP-Derivative-Observations
* https://github.com/SheffieldML/GPy/blob/4b742698151fd89d24be5194287fa7a0f466ca57/GPy/examples/regression.py#L588
* https://www.mdpi.com/1099-4300/22/2/152/htm
* https://gpy.readthedocs.io/en/deploy/_modules/GPy/models/gp_multiout_regression.html
* https://gpflow.readthedocs.io/en/master/notebooks/advanced/multioutput.html
