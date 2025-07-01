Gaussian Processes (GP) are a powerful tool for modeling correlated noise or quasi-periodic signals in time-series data. In CONAN, GP functionality is integrated to handle both photometric light curves (LCs) and radial velocity (RV) datasets. This document provides an overview of how GP works in CONAN, the supported kernels, and how to configure GP for your data.

Overview
--------
CONAN supports GP modeling using three main libraries:
- **George**: A lightweight GP library for stationary and non-stationary kernels.
- **Celerite**: Optimized for scalable GP modeling, particularly for large datasets.
- **Spleaf**: A library for advanced GP kernels, including quasi-periodic and harmonic oscillators.

GPs in CONAN can be used to:
- Model correlated noise in light curves or RV data.
- Capture multidimensional quasi-periodic signals, such as stellar activity or planetary signals.
- Combine multiple kernels to create complex models.

Supported Kernels
-----------------

CONAN supports a variety of kernels from different GP libraries: `ge` for [George](https://george.readthedocs.io/en/latest/user/kernels/), `ce` for [Celerite](https://celerite.readthedocs.io/en/stable/python/kernel/), and `sp` for [Spleaf](https://www.astro.unige.ch/~delisle/spleaf/doc/_autosummary/spleaf.term.html) . 
Each kernel has specific hyperparameters ($h_1$ to $h_4$), representing the GP amplitude, length scale, and additional parameters like quality factor (`Q`) or periodicity (`P`).

### Kernel Functional Forms and Hyperparameters
For a gp acting on the independent variable `x`, where τ = |x - x'| is the difference between two points.

| Kernel & Description | Functional Form | Hyperparameters ($h_{1-4}$) | Available in |
|---------------------|-----------------|-----------------|--------------|
| `mat32`<br>Matern 3/2 kernel for moderately smooth processes | $k(\tau) = \sigma^2(1 + \sqrt{3}\tau/\ell)e^{-\sqrt{3}\tau/\ell}$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit)| George, Celerite, Spleaf |
| `mat52`<br>Matern 5/2 kernel for smoother processes | $k(\tau) = \sigma^2(1 + \sqrt{5}\tau/\ell + \frac{5\tau^2}{3\ell^2})e^{-\sqrt{5}\tau/\ell}$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit)| George, Spleaf |
| `exp`<br>Exponential kernel for rough processes | $k(\tau) = \sigma^2e^{-\tau/\ell}$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit)| George, Celerite, Spleaf |
| `cos`<br>Cosine kernel for strictly periodic signals | $k(\tau) = \sigma^2\cos(2\pi\tau/P)$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $P$: period (`x` unit) | George, Celerite, Spleaf |
| `expsq`<br>Squared exponential for very smooth processes | $k(\tau) = \sigma^2e^{-\frac{\tau^2}{2\ell^2}}$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit)| George, Spleaf |
| `exps2`<br>Exponential sine squared for periodic variations | $k(\tau) = \sigma^2e^{-\sin^2(\pi\tau/P)/2\eta^2}$ |  $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $P$: period (`x` unit), <br>$h_3$ = $\eta$: scale| George, Spleaf |
| `rquad`<br>Rational quadratic for multiple length scales from a $\Gamma$ distribution | $k(\tau) = \sigma^2(1 - \frac{\tau^2}{2\alpha\ell^2})^{\alpha}$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale  (`x` unit), <br>$h_3$ = $\alpha$: scale mixture | George |
| `sho`<br>Simple harmonic oscillator for quasi-periodic signals | $k(\tau) = \sigma^2e^{-(\pi/QP_0)\tau}\times f(Q,P_0)$. <br>f is trig function that depends on Q | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $P_0$: undamped period (`x` unit), <br>$h3$ = $Q$: quality factor | Celerite, Spleaf |
| `qp`<br>Quasi-periodic kernel combining `expsq` with `exps2` | $k(\tau) = \sigma^2\exp(-\frac{\tau^2}{2\ell^2} - \frac{\sin^2(\pi\tau/P)}{2\eta^2})$ | $h_1$ = $\sigma$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit), <br>$h_3$ = $\eta$: [scale](https://doi.org/10.1093/mnras/stab2889) (the inverse of how complex the variations are inside each period. $\eta<<1$ & $\eta>>1$ are high & low complexity, respectively), <br>$h_3$ = $P$: period (`x` unit) | George, Spleaf |
| `qp_sc`<br>Quasi-periodic kernel with sine and cosine components | $k(\tau) = e^{-\tau/\ell}[a\cos(2\pi\tau/P) + b\sin(2\pi\tau/P)]$ | $h_1$ = $\sqrt{a}$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit), <br>$h_3$ = $\sqrt{b}$: amplitude (ppm, rv unit),  <br>$h_4$ = $P$: period (`x` unit) | Spleaf |
| `qp_ce`<br>Quasi-periodic kernel approximation in Celerite | $k(\tau) = \frac{B}{2+C}e^{-\tau/\ell}[\cos(2\pi\tau/P) + (1+C)]$ | $h_1$ = $\sqrt{B}$: amplitude (ppm, rv unit), <br>$h_2$ = $\ell$: lengthscale (`x` unit), <br>$h_3$ = $C$: scale factor, <br>$h_4$ = $P$: period (`x` unit)| Celerite |


Configuring GP in CONAN
-----------------------
GPs can be added to light curves or RV datasets using the `add_GP()` or `add_rvGP()` methods. Below are example configurations:

### Adding GP to Light Curves
```python
lc_obj.add_GP(
                  lc_list      = ["lc1.dat", "lc2.dat"],   # List of light curve files
                  par          = "col0",                   # Column to use as the independent variable
                  kernel       = "mat32",                  # Kernel type
                  operation    = "+",                     # Operation to combine kernels
                  amplitude    = (1, 2, 5),                # Amplitude prior (min, start, max)
                  lengthscale  = (10, 20, 50),             # Length scale prior
                  h3           = None,                     # Third hyperparameter (if required)
                  h4           = None,                     # Fourth hyperparameter (if required)
                  gp_pck       = "ce",                     # GP package ("ge", "ce", or "sp")
                  GP_logUprior = True,                     # Use log-uniform priors
                  verbose      = True                      # Print output
)
```

### Adding GP to Radial Velocity Data
multiplication of two kernels. In this case the second amplitude is set to -1 to disable it. 
```python
rv_obj.add_rvGP(
                  rv_list      = ["rv1.dat", "rv2.dat"],       # List of RV files
                  par          = ("col0",   "col0"),           # Column to use as the independent variable
                  kernel       = ("cos",    "exp"),            # Kernel type
                  amplitude    = ((0.1,2,20),    -1),          # Amplitude prior (min, start, max)
                  lengthscale  = ((0.01,1,100), (0.01,1,60)),  # Length scale prior
                  h3           = None,                         # Third hyperparameter (if required)
                  h4           = None,                         # Fourth hyperparameter (if required)
                  operation    = ["*"],                        # Operation to combine kernels
                  gp_pck       = "ce",                         # GP package ("ge", "ce", or "sp")
                  GP_logUprior = True,                         # Use log-uniform priors
                  verbose      = True                          # Print output
)
```