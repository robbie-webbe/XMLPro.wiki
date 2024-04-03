All simulated data sets will be created by means of the algorithm expounded by Emmanoulopoulos et al. 2013 (MNRAS, 433, 907).

This algorithm is selected over that of Timmer and König 1995, as it has the capability to select underlying PDFds for the simulated lihtcurves which are not constrained to be normally distributed. This is of particular import for simulations of AGN and X-ray Bonary systems where it has been well established that log-normal distributions are a superior description of observable data.

In all cases the generation of simulated lightcurves will follow a similar pattern, as outlined below, and in all cases for each phenomena we simulate lightcurves which both do and do not contain the phenomenon of interest in equal numbers and with similar time domain characteristics. 

Lightcurves are all simulated at specific lengths for ease of saving files, but may be truncated at a later stage during the feature extraction process.

Steps to lightcurve generation:
1. Selection of lightcurve length and binning as per individual phenomena.
2. Description of underlying PSD determined to match the underlying PSDs for objects which can show the phenomenon.
3. Random values are drawn for the underlying PDF for flux values
4. The Emmanoulopoulos algorithm is applied to create lightcurves for both soft and hard bands.
5. The phenomenon of interest is imposed (if necessary) on the soft and/or hard bands.
6. The lightcurves are poissonianly sampled to mimic the effects of Poisson noise.
7. Output files are saved.

***

Specific details as to the creation of simulated lightcurves for the individual phenomena are linked below.

* [Quasi-Periodic Eruption](https://github.com/robbie-webbe/XMLPro/wiki/Simulated-lightcurves-%E2%80%90-Quasi%E2%80%90Periodic-Eruptions)
* [Quasi-Periodic Oscillation](https://github.com/robbie-webbe/XMLPro/wiki/Simulated-Lightcurves-%E2%80%90-Quasi%E2%80%90Periodic-Oscillations)
* Cataclysmic Variable
* Tidal Disruption Event
* Eclipsing Binarie
* Isolated Flare
* Gamma Ray Burst afterglow
* Type-1 X-ray Burst
* Poisson Noise