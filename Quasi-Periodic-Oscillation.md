Quasi-Periodic Oscillations (QPOs) in X-ray sources are relatively common. QPOs have been detected both in X-ray Binaries (XRBs) and a small number of Active Galactic Nuclei (AGN). As QPOs from XRBs are a relatively common phenomenon ([review Ingram 2019](https://ui.adsabs.harvard.edu/abs/2019NewAR..8501524I/abstract)), and because the timescales of such oscillations (second or sub-second) are small in comparison with the total durations of full XMM orbits (120ks+) we focus only on the detection of QPOs in AGN. X-ray QPOs in AGN exist on longer timescales (hours to days).


We simulate QPE lightcurves as follows:

* Baseline lightcurves are simulated with lengths of 120ks, and time binning of 100s.
* Lightcurves are simulated with underlying power spectra with indices of 2.06 in the soft band, and 1.77 in the hard band with random samples selected with a sigma of 0.01 ([Gonzalez-Martin et al., 2012](https://ui.adsabs.harvard.edu/abs/2012A%26A...544A..80G/abstract)).
* The hard band is diminished by a random factor less than 1 in order that it should be dimmer at higher energies, as seen in observational AGN lightcurves. (Step added following examination of real data of QPO sources.)
* Oscillation profiles are randomly sampled for amplitude, period and phase from uniform distributions.
* Periods are randomly sampled as between 1 and 24 hours, and fractional variability amplitudes are in the range from 5-50%.
* The oscillation profile is applied to both the soft and hard band lightcurves.
* Count rates are converted to counts in bins, and are poissonianly sampled to replicate some level of shot noise.
