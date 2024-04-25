For the task of classifying these lightcurves we will be using a series of 42 features which can be derived from the raw time series data, without requiring specific lightcurve lengths or time resolutions. When extracting features for classifying against different phenomena we will necessarily require a variety of different time bin lengths, due to the temporal natures of the different phenomena.

These features are also selected in order to attempt to reduce the computational load during their calculation, such that they can be determined quickly for detections in new observations on an ongoing basis. The features are listed below:


1. Proportion of time bins where the count rate is greater than mean - 5 sigma
2. Proportion of time bins where the count rate is greater than mean - 4 sigma
3. Proportion of time bins where the count rate is greater than mean - 3 sigma
4. Proportion of time bins where the count rate is greater than mean - 2 sigma
5. Proportion of time bins where the count rate is greater than mean - 1 sigma

6. Proportion of time bins where the count rate is greater than mean + 1 sigma
7. Proportion of time bins where the count rate is greater than mean + 2 sigma
8. Proportion of time bins where the count rate is greater than mean + 3 sigma
9. Proportion of time bins where the count rate is greater than mean + 4 sigma
10. Proportion of time bins where the count rate is greater than mean + 5 sigma

11. Proportion of time bins where the count rate is within mean +/- 1 sigma
12. Proportion of time bins where the count rate is within mean +/- 2 sigma
13. Proportion of time bins where the count rate is within mean +/- 3 sigma
14. Proportion of time bins where the count rate is within mean +/- 4 sigma
15. Proportion of time bins where the count rate is within mean +/- 5 sigma