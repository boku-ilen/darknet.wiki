Code for processing and analysis of viewing direction data (yaw, pitch, roll):
[3DOFAnalysis](https://github.com/boku-ilen/darknet/tree/master/_3DOFAnalysis)

* [parsing json dump from 2019 to extract viewing direction data](https://github.com/boku-ilen/darknet/tree/master/_3DOFAnalysis/WorkshopsJSONParser.py), after small adaptions the script can be used to extract any other data
* [workshops data preprocessing](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataPreparation.ipynb), data from workshops 2019 has been extracted, pitch and yaw angles have been computed (roll information is not available at this point) and exported as json for further analysis. Unfortunately, data is not complete because of error when saving data with viewport (x,z,y) y<0
* [workshops data analysis](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataAnalysis.ipynb), splitting data into users based on noted times of VR usage and an attempt to sort out problematic data. However, even such data quality doesn't seem to be enough to perform further analysis
* [workshops data split based on VR images](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataAnalysis_BasedOnScreenshots.ipynb), splitting data based on movement in VR images


![Six Degrees Of Freedom](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/6DOF.png)

