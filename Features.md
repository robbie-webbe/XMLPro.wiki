For the task of classifying these lightcurves we will be using a series of 42 features which can be derived from the raw time series data, without requiring specific lightcurve lengths or time resolutions. When extracting features for classifying against different phenomena we will necessarily require a variety of different time bin lengths, due to the temporal natures of the different phenomena.

These features are also selected in order to attempt to reduce the computational load during their calculation, such that they can be determined quickly for detections in new observations on an ongoing basis. The features are listed below:


1 - 5. Proportion of time bins where the count rate is greater than mean - 5/4/3/2/1 * sigma

6 - 10. Proportion of time bins where the count rate is greater than mean + 1/2/3/4/5 sigma

11 - 15. Proportion of time bins where the count rate is within mean +/- 1/2/3/4/5 sigma

16. Interquartile range / sigma
17. sigma / range
18. IQR / range

19 - 21. Proportional position of the LQ/Median/UQ within the range

22 - 24. LQ/Median/UQ - mean / sigma