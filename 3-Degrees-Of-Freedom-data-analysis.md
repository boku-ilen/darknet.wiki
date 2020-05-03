Following files present a way which had to be done, to get know viewing direction data collected in workshops 2019 and formulate recommendations for the future (see ilen-q):

* [parsing json dump from 2019 to extract viewing direction data](https://github.com/boku-ilen/darknet/tree/master/_3DOFAnalysis/WorkshopsJSONParser.py), after small adaptions the script can be used to extract any other data
* [workshops data preprocessing](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataPreparation.ipynb), data from workshops 2019 has been extracted, pitch and yaw angles have been computed (roll information is not available at this point) and exported as json for further analysis. Unfortunately, data is not complete because of error when saving data with viewport (x,z,y) y<0
* [workshops data analysis - first steps](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataAnalysis.ipynb), splitting data into users based on noted times of VR usage and an attempt to sort out problematic data. However, even such data quality doesn't seem to be enough to perform further analysis
* [workshops data - alternative splitting](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/WorkshopsScreenshotsWithMovement.ipynb), splitting data based on movement information computed from in VR images, data has been exported as csv
* [workshops data presentation after alternative splitting](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Workshops3DOFDataAnalysis_BasedOnScreenshots.ipynb), presentation of angles data for movement periods

Following files present proposed procedure of distinguishing between orientation and freelook data and classification of new data based on clusters (for more details about the planned study see ilen-q):
* [first draft of analysis proposed for a study](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Study3DOFDataAnalysis.ipynb)
* [demo-study data analysis](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/Study3DOFDataAnalysis_DemoData.ipynb), complete data analysis and new data labels prediction have been implemented


![Six Degrees Of Freedom](https://github.com/boku-ilen/darknet/blob/master/_3DOFAnalysis/6DOF.png)

