Parameters in CONAN can be configured to share the same values during the fit, thereby allowing to effectively constrain the model. This is done using the shared_params input to the `run_fit()` function.

For example , to share GP parameters across different light lightcurves or RV data, we create a dictionary that maps one or several "recipient" parameters to one "donor" parameter in the format: ``shared_params = { donor : [recipient]}``

```python
shared_params = { 'GPlc1_len1_col0’ : [ f'GPlc{n}_len1_col0' for n in range(2,9) ],   #lcs n=2–9 take same gp lengthscale as lc1
                  'GPlc1_Amp1_col0' : [ f'GPlc{n}_Amp1_col0' for n in range(2,9) ]    #lcs n=2–9 take same gp amplitude   as lc1
                 }

result = CONAN.run_fit(lc_obj        = lc_obj,
                       rv_obj        = None,
                       fit_obj       = fit_obj, 
                       out_folder    = "output", 
                       shared_params = shared_params
                  )
```


Note that the names of the varying or all parameters can be obtained by running 

```python
varying_pars = CONAN.get_parameter_names(lc_obj, rv_obj, fit_obj, varying=True)
all_pars = CONAN.get_parameter_names(lc_obj, rv_obj, fit_obj, varying=False)
```