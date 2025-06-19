# Lightcurve model

**The planetary model** for each lightcurve is given by:

$P_{LC} = F_{tra}(1+F_{EV}+F_{DB}) +F_{occ}F_p~$; where
* $F_{tra}$ is the transit model generated with the Mandel & Agol analytic routine for a planet transiting a limb-darkened star
* $F_{occ}$ is the occultation model also generated with the Mandel & Agol codes but without limb darkening
* $F_p$ is the planet's phase variation model modeled with a `cosine` or `lambertian` function in phase angle $\phi$
  * $\phi = \nu + \omega - {\pi}/2$;  with $\nu$ being the true anomaly and $\omega$ being the argument of periastron of the planetary orbit
  * Thus, $\phi=0$ at mid-transit and $\phi=\pi$ at mid-occultation. For circular orbit $\phi=2\pi$ phase

* $F_{EV} = −A_{EV} [\cos(2\phi)+ f_1 \cos(\phi) + f_2 \cos(3\phi) + f_0]$ is the stellar ellipsoidal variation signal due to tidal interaction with the planet. The constant $f_0 = 1-f_1-f_2$, so that the stellar flux signal is 0 at mid-occultation
* $F_{DB} = A_{DB} \sin(\phi)$ is the Doppler boosting signal due to the stellar velocity induced by the planet.


```python
from CONAN.models import Planet_LC_Model
import matplotlib.pyplot as plt
import numpy as np

rho_star = 1.5    #g/cm^3
Duration = None   # the transit duration (in days) can be specified instead of rho_star
T0       = 1880   #days
RpRs     = 0.05   #planet radius in units of stellar radius
b        = 0.5    #impact parameter
per      = 3.5    # days
sesinw   = 0.1    #sqrt(ecc)*np.sin(np.deg2rad(w))
secosw   = 0.1    #sqrt(ecc)*np.cos(np.deg2rad(w))
q1       = 0.3    #limb darkening coefficient1 (Kipping2013 parameterization)
q2       = 0.2    #limb darkening coefficient2 (Kipping2013 parameterization)
occ      = 700    #ppm; occultation depth
Fn       = None   #ppm; None for no phase variations
delta    = None   #deg; None for no phase variations
A_ev     = 0      #ppm; amplitude of ellipsoidal variation
A_db     = 0      #ppm; amplitude of doppler boosting

time     = np.linspace(T0-0.75*per, T0+0.75*per, int(3.5*per*24*60/2)) #2min cadence
```
```python
#transit and occ without phase variations
P_lc1 = Planet_LC_Model(rho_star=rho_star, dur=Duration, T0=T0, RpRs=RpRs, b=b, per=per,
                            sesinw=sesinw, secosw=secosw, q1=q1, q2=q2, occ=occ, Fn=Fn, 
                            delta=delta, A_ev=A_ev, A_db=A_db,npl=npl)
flux1,_ = P_lc1.get_value(time)


#transit and occ with phase variations
Fn    = 100
delta = 10

P_lc2 = Planet_LC_Model(rho_star=rho_star, dur=None, T0=T0, RpRs=RpRs, b=b, per=per,
                            sesinw=sesinw, secosw=secosw, q1=q1, q2=q2, occ=occ, Fn=Fn, 
                            delta=delta, A_ev=A_ev, A_db=A_db,npl=npl)

flux2,_ = P_lc2.get_value(time, model_phasevar=True)

plt.plot(time, flux1, label='LC without phase variations')
plt.plot(time, flux2, "--", label='LC with phase variations')
plt.legend()
```
![image](https://github.com/user-attachments/assets/59cd18ab-1595-4fdf-8e74-fbce3bf92617)


Note that `CONAN` allows the user to define a custom function to modify or replace $P_{LC}$ if desired [see here](https://github.com/titans-ge/CONAN/wiki/Using-custom-functions)


The lightcurve model $P_{LC}$ can account for light contamination in the aperture by including a contamination factor, $c = f_c/f_t$, which is the ratio of the total contaminating flux to the target flux in the aperture. We then have that $P_{LC} = \frac{c+P_{LC}}{1+c}$ 

**The baseline model** for each lightcurve is constructed from functions acting on $X_i$: the decorrelating vector in column $i$ of the input lightcurve. $i=0$ is the time array, $i=[1,2]$ are the flux and flux_err and cannot be used in the baseline model, while $i=[3:8]$ can contain any array of interest for use in decorrelation, such as `airmass`, `x-shift`, `y-shift`, etc. The baseline model is a combination of:

* Parametric polynomial function: $B_{poly} = \mathrm{offset} + \sum_{i=0}^{8} (A_iX_i + B_iX_i^2)~$.

* Sinusoidal model: $B_{sine} = \sum_{i=0}^{8}\sum_{n=1}^{3} ( A_n\sin(n\theta_i) + B_n\cos(n\theta_i))~$; where $\theta_i = 2\pi(X_i-x_0)/P$ and $x_0$ is the zero phase.

* Gaussian Process model: $B_{GP} = k(\tau_i)~$; where $k$ is a [defined kernel](https://github.com/titans-ge/CONAN/wiki/Gaussian-Processes-with-CONAN) and $\tau_i=|X_i - X_i^0|$ is the difference between two $X_i$ points. 

* Spline function: $B_{spl} = S_{d,k}(X_i)~$; where S is a $d$ degree spline function with knots spaced by $k$ (in units of $X_i$)  

**The total lightcurve model**: $M_{LC} = P_{LC}*(B_{poly}+B_{sine})*B_{spl} + B_{GP}~$


# Radial Velocity model

**The planetary model** for each radial velocity curve is given by:

$P_{RV} = K * (\cos(\nu + \omega) + e\cos(\omega)) + \gamma~$; where
* $K$ is the semi-amplitude of the radial velocity signal in the units of the data (m/s or km/s).
* $e$ is the orbital eccentricity
* $\gamma$ is the systemic velocity in same unit as $K$
```python
from CONAN.models import Planet_RV_Model

K     = 28 #m/s; semi-amplitude of the radial velocity signal
Gamma = 150 #m/s; systemic velocity

P_rv,_ = Planet_RV_Model(time, T0=T0, per=per, K=K, sesinw=sesinw, secosw=secosw, Gamma=Gamma) 

plt.plot(time, P_rv, label='RV without phase variations')
plt.axhline(Gamma, color='k', ls='--')
plt.ylabel('RV (m/s)')
plt.xlabel('Time (days)')
```

![image](https://github.com/user-attachments/assets/98867ec1-02ef-4652-82c0-b7d8b62c2500)

**The baseline model** for each RV curve is similarly constructed from functions acting on $X_i$: the decorrelating vector in column $i$ of the input RV. $i=0$ is the time array, $i=[1,2]$ are the RV and RV_err and cannot be used in the baseline model, while $i=[3:6]$ can contain any array of interest for use in decorrelation, such as `BIS`, `FWHM`, `S'HK`, etc. The baseline model is a combination of $B_{poly}$, $B_{spl}$, and  $B_{GP}$, similar to the lightcurve definitions.


**The total lightcurve model**: $M_{RV} = P_{RV}+B_{poly}+B_{spl}+B_{GP}~$





