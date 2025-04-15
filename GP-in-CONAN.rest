Gaussian Processes (GP) in CONAN
================================

Gaussian Processes (GP) are a powerful tool for modeling correlated noise or quasi-periodic signals in time-series data. In CONAN, GP functionality is integrated to handle both photometric light curves (LCs) and radial velocity (RV) datasets. This document provides an overview of how GP works in CONAN, the supported kernels, and how to configure GP for your data.

Overview
--------
CONAN supports GP modeling using three main libraries:

- **George**: A lightweight GP library for stationary and non-stationary kernels.

- **Celerite**: Optimized for scalable GP modeling, particularly for large datasets.

- **Spleaf**: A library for advanced GP kernels, including quasi-periodic and harmonic oscillators.


GPs in CONAN can be used to:
- Model correlated noise in light curves or RV data.
- Capture quasi-periodic signals, such as stellar activity or planetary signals.
- Combine multiple kernels to create complex models.

Supported Kernels
-----------------
CONAN supports a variety of kernels for each GP library. The kernels are categorized as follows:

1. **George Kernels**:

   - `mat32`: Matern 3/2 kernel.
   - `mat52`: Matern 5/2 kernel.
   - `exp`: Exponential kernel.
   - `cos`: Cosine kernel.
   - `expsq`: Exponential squared kernel.
   - `qp`: Quasi-periodic kernel (combines `expsq` and `exps2`).

2. **Celerite Kernels**:

   - `mat32`: Matern 3/2 kernel.
   - `exp`: Exponential kernel.
   - `cos`: Cosine kernel.
   - `sho`: Simple harmonic oscillator kernel.
   - `qp_ce`: Quasi-periodic kernel approximation.

3. **Spleaf Kernels**:

   - `mat32`: Matern 3/2 kernel.
   - `mat52`: Matern 5/2 kernel.
   - `exp`: Exponential kernel.
   - `cos`: Cosine kernel.
   - `sho`: Simple harmonic oscillator kernel.
   - `expsq`: Exponential sine kernel.
   - `exps2`: Exponential sine squared kernel.
   - `qp`: Quasi-periodic kernel.
   - `qp_sc`: Quasi-periodic kernel with sine and cosine components.
   - `qp_mp`: Multi-periodic kernel.

Each kernel has specific hyperparameters, such as amplitude, length scale, and additional parameters like quality factor (`Q`) or periodicity (`P`).

Configuring GP in CONAN
-----------------------
GPs can be added to light curves or RV datasets using the `add_GP` or `add_rvGP` methods. Below is an example configuration:

### Adding GP to Light Curves
```python
lc_obj.add_GP(
               lc_list=["lc1.dat", "lc2.dat"],  # List of light curve files
               par=["col0"],                    # Column to use as the independent variable
               kernel=["mat32"],                # Kernel type
               operation=["+"],                 # Operation to combine kernels
               amplitude=[(1, 2, 5)],           # Amplitude prior (min, start, max)
               lengthscale=[(10, 20, 50)],      # Length scale prior
               h3=None,                         # Third hyperparameter (if required)
               h4=None,                         # Fourth hyperparameter (if required)
               gp_pck="ce",                     # GP package ("ge", "ce", or "sp")
               GP_logUprior=True,               # Use log-uniform priors
               verbose=True                     # Print output
)
```

### Adding GP to Radial Velocity Data
```python
rv_obj.add_rvGP(
                  rv_list=["rv1.dat", "rv2.dat"],  # List of RV files
                  par=["col0"],                    # Column to use as the independent variable
                  kernel=["mat32"],                # Kernel type
                  operation=["+"],                 # Operation to combine kernels
                  amplitude=[(1, 2, 5)],           # Amplitude prior (min, start, max)
                  lengthscale=[(10, 20, 50)],      # Length scale prior
                  h3=None,                         # Third hyperparameter (if required)
                  h4=None,                         # Fourth hyperparameter (if required)
                  gp_pck="ce",                     # GP package ("ge", "ce", or "sp")
                  GP_logUprior=True,               # Use log-uniform priors
                  verbose=True                     # Print output
)
```