Creating a training dataset:
1. Create pairs of images using [landscapelab](https://github.com/boku-ilen/landscapelab) and save them in two orders
* (...)to_train/ -> folder for images used as a training dataset, an image name must start with '-1'
* (...)to_extract/ -> folder for images for almost identical images, but objects to be labelled are rendered in an unnatural pink colour, an identical image name but '2-' instead '-1' 
2. Use [BboxExtractor](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/BboxExtractor)
* set a directory path in config.json to the to_extract folder and other parameters if needed
* for each image that has any pink object (to_extract folder) a text file with object labels and position of bounding boxes is created (to_train folder)
3. Use [LabelTester](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/LabelTester)
* set a directory path in config.json to the to_train folder and other parameters if needed
* for each text file (except for "retour_train.txt") an image with the identical name will be found and bounding boxes saved in the text file are drawn. The pair of images (the original image with bounding boxes drawn and the one with pink pixels) are saved together (concatenated) in another folder
* check manually quality of your training dataset
* if you want to remove any image from the training dataset, move it from to_extract folder and make sure to remove also a text file with the same name from to_train folder
4. Use [TrainingFileExporter](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/TrainingFileExporter)
* set a directory path in config.json to the to_train folder and other parameters if needed
* retour_train.txt will be created -> a list of all images in the folder (for a training dataset), an image name will be saved only if in the same folder there is also a text file with the same name as the image