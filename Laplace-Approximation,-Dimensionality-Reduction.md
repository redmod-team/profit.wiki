Goal: Implement the following features into proFit and test them on realistic data.

1) Additional variance in posterior due to unknown hyperparameters around their maximum-a-posterior/maximum-likelihood value. This is treated via the Laplace approximation, i.e. fitting a Normal distribution around the optimum.
2) Describe rotatable tensor of length scales via $exp(-1/2 (x-x0)R^T R(x-x0)^T$ kernel. In the 1D case, $R=1/l$.
3) Active learning: Where to choose next sampling points to get most information about $R$. This is done where discrepancy in posterior variance between using optimized (MAP) values only and Laplace approximation is biggest.

Finally, the system will be able to identify directions in the input space to which the output is less sensitive (long length scale). This is useful for dimensionality reduction.

The referenced work describes how this is done and provides a Matlab implementation.

### References
* http://auai.org/uai2014/proceedings/individuals/152.pdf
* https://github.com/rmgarnett

Also:
* https://papers.nips.cc/paper/4657-active-learning-of-model-evidence-using-bayesian-quadrature.pdf
* http://papers.nips.cc/paper/7838-automating-bayesian-optimization-with-bayesian-optimization.pdf
