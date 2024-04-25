Quasi-Periodic Eruptions (QPEs) are a novel phenomenon in X-ray astronomy having only been discovered in 2019 ([Miniutti 2019](https://ui.adsabs.harvard.edu/abs/2019Natur.573..381M/abstract)). Their existence is limited to a small number of low black hole-mass AGN, with nearly pure thermal spectra. They are characterised by large amplitude and short duration bursts, largely contained to lower photon energies, below 2keV.

We simulate QPE lightcurves as follows:

* Baseline lightcurves are simulated with lengths of 120ks, and time binning of 250s.
* Lightcurves are simulated with underlying power spectra with indices of 2.06 in the soft band, and 1.77 in the hard band with random samples selected with a sigma of 0.01 ([Gonzalez-Martin et al., 2012](https://ui.adsabs.harvard.edu/abs/2012A%26A...544A..80G/abstract)).
* The hard band lightcurves are diminished by a factor of a random uniform value between 0 and 1 to reflect that QPE sources tend to have softer spectra.
* Eruption profiles are randomly sampled for amplitude, duration and duty cycle from exponentially modified normal distributions based on observed values.
* The eruption profile is applied to the soft band lightcurve only.
* Count rates are converted to counts in bins, and are poissonianly sampled to replicate some level of shot noise.
