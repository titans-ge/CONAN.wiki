Parameters are defined in `CONAN` in 4 formats:
- **Fixed**:                  int/float e.g `q1` = 0.5
- **Normal prior**:           tuple of length 2 --> (mean,sigma) e.g. `rho_star` = (0.5,0.03)
- **Uniform prior**:          tuple of length 3 --> (min, start,max) e.g. `Period` = (0,0.5,1) 
- **LogUniform prior**:       tuple of length 4 with 'LU' as the last element --> (min, start, max, 'LU') e.g. `rho_star` = (0.001,0.5,100, 'LU') 
- **truncated normal prior**: tuple of length 4 --> (min,max,mu,sigma) e.g `q1`=(0,1,0.2,0.1)
