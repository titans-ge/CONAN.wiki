Custom functions allow the user to modify the model used in CONAN to fit lightcurves, RVs, or indeed any type of dataset.

There are two types of custom functions that can be implemented in CONAN:
### Model-modifying function: 
Here the custom function is designed to modify CONAN's built-in LC or RV model. e.g., including a Rossiter-McLaughlin (RM) anomaly signal to the RV model requires the user to define the `custom_RM_model()` and an operator function `op_func()` that defines how to combine the output of the RM model with the inbuilt RV model.

### Model-replacing function:
Here the custom function completely replaces CONAN's built-in LC or RV model. e.g., to model transits of non-spherical planets, the user will define the model and specify to `replace_model`. This functionality is useful as it allows the user to fit any type of dataset with their own model