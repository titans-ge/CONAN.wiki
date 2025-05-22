# Light curve model

The astrophysical model in for the lightcurve is given by

$M_{LC} = F_{tra}(1+F_{EV}+F_{DB}) +F_{occ}F_p~$; where
* $F_{tra}$ is the transit model generated with the Mandel & Agol analytic routine for a planet transiting a limb-darkened star
* $F_{occ}$ is the occultation model also generated with the Mandel & Agol codes but without limb darkening
* $F_p$ is the planet's phase variation model modeled with a cosine or lambertian function in phase angle $\phi$
  * $\phi = \nu + \omega - {\pi}/2$;  with $\nu$ being the true anomaly and $\omega$ being the argument of periastron of the planetary orbit
  * Thus, $\phi=0$ at mid-transit and $\phi=\pi$ at mid-occultation. For circular orbit $\phi=2\pi$ phase

* $F_{EV} = −A_{EV} [\cos(2\phi)+ f_1 \cos(\phi) + f_2 \cos(3\phi) + f_0]$ is the stellar ellipsoidal variation signal due to tidal interaction with the planet. The constant $f_0 = 1-f_1-f_2$, so that the stellar flux signal is 0 at mid-occultation
* $F_{DB} = A_{DB} \sin(\phi)$ is the Doppler boosting signal due to the stellar velocity induced by the planet.

The light curve model $M_{LC}$ can account for contamination in the aperture by including a contamination factor, $c = f_c/f_t$ which is the fraction of contaminating flux to total flux in aperture. We then have that: $M_{LC} = \frac{c+M_{LC}}{1+c}$ 
