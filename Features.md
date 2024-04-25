For the task of classifying these lightcurves we will be using a series of 42 features which can be derived from the raw time series data, without requiring specific lightcurve lengths or time resolutions. When extracting features for classifying against different phenomena we will necessarily require a variety of different time bin lengths, due to the temporal natures of the different phenomena.

These features are also selected in order to attempt to reduce the computational load during their calculation, such that they can be determined quickly for detections in new observations on an ongoing basis. Where definitions of features are in agreement with those defined in specific papers, or have methodologies described in specific papers those will be appropriately referenced. The features are listed thus:


* Proportion of time bins where the count rate is greater than mean - 5/4/3/2/1 * sigma (Features 1-5)
* Proportion of time bins where the count rate is greater than mean + 1/2/3/4/5 sigma (feat. 6-10)
* Proportion of time bins where the count rate is within mean +/- 1/2/3/4/5 sigma (feat. 11-15)
* Interquartile range / sigma (feat. 16)
* sigma / range (feat. 17)
* IQR / range (feat. 18)
* Proportional position of the LQ/Median/UQ within the range (feat. 19-21)
* LQ/Median/UQ - mean / sigma (feat. 22-24)
* Maximum absolute difference between consecutive points / sigma (feat. 25)
* Kurtosis (feat. 26)
* Skew (feat. 27)
* Robust median statistic *
* Median Absolute Deviation / sigma
* Reverse Cross-correlation normalised by sigma
* Autocorrelation peak beyond the first zero
* Consecutive same-sign deviation proportion *
* Consecutive same-sign difference deviation proportion
* Lomb-Scargle periodogram peak **
* Reduced chi-square against a constant value
* Normalised excess variance *
* Number of peaks from Bayesian block analysis / number of data points ***
* Amplitude of largest Bayesian flare / sigma
* Anderson-Darling test
* S_B variability detection statistic *
* Von Neumann ratio *
* Excess Abbe value *




