Gaussian process (GP) regression is a kernel-based technique. It involves inversion of a Gram matrix built from a kernel function. This matrix is the same that is found in radial basis function (RBF) interpolation. Adding noise regularizes this matrix. Both, length scales and noise level are optimized as hyperparameters within GP regression.

## Inverting the Gram matrix

There are two limiting cases with the Gram matrix. The result with respect to the eigenspectrum of the matrix is similar to the uncertainty relation of the Fourier transform. Broad things in one space become narrow in the other, and vice versa.

1) Kernels overlap a lot -> full and badly conditioned matrix, narrow spectrum:
In that case the system should be solved by a truncated eigenvalue decomposition, as only a few eigenvalues will contribute in a narrow spectrum. A good library to do this iteratively is PRIMME, which outperforms usual Lanczos methods ("eigs") by orders of magnitude. Performance is typically a few 0.1s for finding 100 eigenpairs of a matrix with n=1000-2000 rows. The majority of small eigenvalues converges rapidly towards the noise variance (nugget). This allows to easily compute the log-determinant needed for the log marginal likelihood in good approximation.

If memory becomes a bottleneck. If n >> 10000 the number of entries n^2 will not fit RAM. Then the linear operator should be evaluated directly instead of storing the matrix. This induces a penalty of factor 10 when using a squared exponential kernel.

2) Kernels overlap little -> sparse and well-conditioned matrix, broad spectrum
Here it should be better to store the matrix in a sparse format and use a direct solver. Storing eigenvectors becomes memory-intensive, and a LU decomposition, maybe with dropping small values (ILU), is more efficient.  When memory runs out, one has to switch to an iterative solver such as CG or GMRES. 

Adding more training points will shift towards 1) while optimizing hyperparameters to finer scales shifts to 2) . Noisy experimental data and well-sampled smooth data will correspond to 1). Undersampled noise-free data that should be interpolated will more tend to 2).

### Strategy for matrices that fit memory

a) Compute first 10 Eigenvalues and extrapolate spectral decay to estimate number of required eigenvalues to compute.
b) Decide whether Cholesky would be slower or faster. Typically, eigendecomposition is faster when less than 5% of eigenvalues need to be computed.