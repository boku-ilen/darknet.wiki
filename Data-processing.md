Creating a training dataset:
1. Create pairs of images using [landscapelab](https://github.com/boku-ilen/landscapelab) and save them in two orders
* (...)to_train/ -> folder for images used as a training dataset
* (...)to_extract/ -> folder for images for almost identical images, but objects to be labelled are rendered in an unnatural pink colour
2. Use [BboxExtractor](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/BboxExtractor)
* set a directory path in config.json and other parameters if needed
* for each image that has any pink object (to_extract folder) a text file with object labels and position of bounding boxes is created (to_train folder)
3. Use [LabelTester](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/LabelTester)
* set a directory path in config.json and other parameters if needed
* for each text file (except for "retour_train.txt") an image with the identical name will be found and bounding boxes saved in the text file are drawn. The pair of images (the original image with bounding boxes drawn and the one with pink pixels) are saved together (concatenated) in another folder
* check manually quality of your training dataset
4. Use [TrainingFileExporter](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/TrainingFileExporter)
* set a directory path in config.json and other parameters if needed
* retour_train.txt will be created -> a list of all images in a training dataset