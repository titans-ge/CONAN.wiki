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

The lightcurve model $P_{LC}$ can account for light contamination in the aperture by including a contamination factor, $c = f_c/f_t$, which is the ratio of the total contaminating flux to the target flux in the aperture. We then have that $P_{LC} = \frac{c+P_{LC}}{1+c}$ 

**The baseline model** for each lightcurve is constructed from functions acting on $X_i$: the decorrelating vector in column $i$ of the input lightcurve. $i=0$ is the time array, $i=[1,2]$ are the flux and flux_err and cannot be used in the baseline model, while $i=[3:8]$ can contain any array of interest for use in decorrelation, such as `airmass`, `x-shift`, `y-shift`, etc. The baseline model is a combination of:

* Parametric polynomial function: $B_{poly} = \mathrm{offset} + \sum_{i=0}^{8} (A_iX_i + B_iX_i^2)~$.

* Sinusoidal model: $B_{sine} = \sum_{i=0}^{8}\sum_{n=1}^{3} ( A_n\sin(n\theta_i) + B_n\cos(n\theta_i))~$; where $\theta_i = 2\pi(X_i-x_0)/P$ and $x_0$ is the zero phase.

* Gaussian Process model: $B_{GP} = k(\tau_i)~$; where $k$ is a [defined kernel](https://github.com/titans-ge/CONAN/wiki/Gaussian-Processes-with-CONAN) and $\tau_i=|X_i - X_i^0|$ is the difference between two $X_i$ points. 

* Spline function: $B_{spl} = S(X_i)~$; whereS is a $k$ degree spline function with knots at $t$

**The total lightcurve model**: $M_{LC} = P_{LC}*(B_{poly}+B_{sine})*B_{spl} + B_{GP}~$


# Radial Velocity model

**The planetary model** for each radial velocity curve is given by:

$P_{RV} = K * (\cos(\nu + \omega) + e\cos(\omega)) + \gamma~$; where
* $K$ is the semi-amplitude of the radial velocity signal in the units of the data (m/s or km/s).
* $e$ is the orbital eccentricity
* $\gamma$ is the systemic velocity in same unit as $K$

**The baseline model** for each RV curve is similarly constructed from functions acting on $X_i$: the decorrelating vector in column $i$ of the input RV. $i=0$ is the time array, $i=[1,2]$ are the RV and RV_err and cannot be used in the baseline model, while $i=[3:6]$ can contain any array of interest for use in decorrelation, such as `BIS`, `FWHM`, `S'HK`, etc. The baseline model is a combination of $B_{poly}$, $B_{spl}$, and  $B_{GP}$, similar to the lightcurve definitions.


**The total lightcurve model**: $M_{RV} = P_{RV}+B_{poly}+B_{spl}+B_{GP}~$





