Generation of labeled data sets:

1. Create pairs of images [(see: landscapelab wiki)](https://github.com/boku-ilen/landscapelab/wiki) and save them in two orders:
* e.g. `data/` -> folder for images used for the training and validation, currently an image name must start with '1-'
* e.g. `supporting_data/` -> folder for images for almost identical images, but objects to be labelled are rendered in an unnatural pink colour, an identical image name but '2-' instead '1-' 
* **if you already have training images and text files (with the darknet format), you can still take use of 4, 5 and 6 points**

2. Use [DataSetGenerator](https://github.com/boku-ilen/darknet/tree/master/_DataProcessing) for further steps:

* `python.exe -m DataSetGenerator -h` -> see all available arguments, their description and shortcuts!
* set your paths and other configurations in [config](https://github.com/boku-ilen/darknet/blob/master/_DataProcessing/DataSetGenerator/config.py) or use needed arguments when starting a program from command line
* four available commands are described in the following points

3. `python.exe -m DataSetGenerator create` -> save automatically extracted bounding boxes in text files: for each supporting image (with any pink object) a text file with object labels and position of bounding boxes will be created (in data folder). When generating the text files, labels for each image can be rejected (with `r` key) or confirmed (with any other key). If rejected, the text files will be moved into a new folder which will be ignored in further steps (actual images without text files with labels are automatically ignored so they can be left in the `data/` folder. If you want to split the class into smaller and bigger objects in two separate classes, use `--split_height` parameter. Objects higher than given split height will get a `--label` class and smaller or equal to given split height will get a class `--label+1`
* taken arguments (default or set): `--supporting_path`, `--data_path`, `--text_extension`, `--label`, `--hsv_lower`, `--hsv_upper, --split_height`
* example: `python.exe -m DataSetGenerator create --data_path _test_data/data/ --hsv_lower 148 255 180`

4. `python.exe -m DataSetGenerator test` -> saves concatenated images: images for training or validation with drawn bounding boxes and supporting images. If supporting images are not available, only single images with bounding boxes will be saved. The quality of your training data set should be checked manually by looking at concatenated images with drawn bounding boxes (some improvements will be implemented). If you want to remove any image from the training dataset, make sure to remove a text file with the same name from `data/`folder. The image can remain in `data/` folder since an image without the text file will be skipped. Remove the image from `supporting_data/` if you don't want to use it in the future.
* taken arguments (default or set): `--supporting_path`, `--data_path`, `--concatenation_path`, `--image_extension`, `--text_extension`
* example: `python.exe -m DataSetGenerator test --concatenation_path _test_data/concat --image_extension .png`

5. `python.exe -m DataSetGenerator split` -> randomly moves images and text files from `data/` into two folders: for training (default 80%) and validation data (default 20%). If a text file for the image is missing (or the other way), the image remains in the original folder
* taken arguments (default or set): `--data_path`, `--training_data_path`, `--validation_data_path`, `--image_extension`, `--text_extension`, `--validation_split`
* example: `python.exe -m DataSetGenerator split --validation_split 0.25`
* if you need also a test data set, split data twice, e.g. first: 100% into 70/30% (0.3) and than 30% into 15/15% (0.5) to achieve 70% training, 15% validation and 15% test data 

6. `python.exe -m DataSetGenerator export` -> creates a text file (`--export_filename`) with the list of all paths to images which should be used for training or validation (choose a data set with `--export_data_set`). An image name will be saved only if in the same folder there is also a text file with the same name as the image. Images paths (`--export_path`) must not be the same as local, they should fit to the darknet structure
* taken arguments (default or set): `--training_data_path`, `--validation_data_path`, `--image_extension`, `--text_extension`, `--export_filename`, `--export_path`, `--export_data_set`
* example: `python.exe -m DataSetGenerator export --export_filename retour_train --export_path data/retour/ --export_data_set training`