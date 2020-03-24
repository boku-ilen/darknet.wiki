Creating a training dataset:

1. Create pairs of images [(see: wiki page)](https://github.com/boku-ilen/darknet/wiki/Pairs-of-images-generation) and save them in two orders:
* e.g. `data/` -> folder for images used for the training, currently an image name must start with '1-'
* e.g. `supporting_data/` -> folder for images for almost identical images, but objects to be labelled are rendered in an unnatural pink colour, an identical image name but '2-' instead '1-' 

2. Use [DataSetGenerator](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing) for further steps:

* `python.exe -m DataSetGenerator -h` (or [see config](https://github.com/boku-ilen/darknet/blob/master/_DataProcessing/DataSetGenerator/config.py)) -> see all available arguments and their description

* save automatically extracted bounding boxes in text files: for each supporting image (with any pink object) a text file with object labels and position of bounding boxes will be created (in data folder)
* `python.exe -m DataSetGenerator create` (+ optional arguments for setting other than default paths etc)



--old--

3. Draw bounding boxes using [LabelTester](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/LabelTester)
* set a directory path in config.json to the to_train folder and other parameters if needed
* for each text file (except for "retour_train.txt") an image with the identical name will be found and bounding boxes saved in the text file are drawn. The pair of images (the original image with bounding boxes drawn and the one with pink pixels) are saved together (concatenated) in another folder
* check manually quality of your training dataset looking at concatenated images with drawn bounding boxes
* if you want to remove any image from the training dataset, move it from to_extract folder and make sure to remove also a text file with the same name from to_train folder

4. Split data into training (default 80%) and validation (default 20%) dataset using [DataSplitter](https://github.com/boku-ilen/darknet/blob/master/_DataProcessing/DataSplitter)
* set a directory path in config.json to the to_train folder (there should be not only images but created with BboxExtractor text files), your own paths for validation and final training dataset and other parameters if needed
* images with their text files will be randomly moved to validation or training folder
* images for which there is no text file with the same name will stay in the original to_train folder

5. Export list of images to train or to validate using [TrainingFileExporter](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing/TrainingFileExporter)
* set a directory path in config.json to the folder with validation or final training dataset, a name of text file which will be created and other parameters if needed
* a text file will be created -> a list of all images in the folder (for validation or final training dataset), an image name will be saved only if in the same folder there is also a text file with the same name as the image