YOLOv3 training and evaluation with darknet on Linux (default configuration for one class):

1. Change Makefile if needed (default GPU=1 and CUDNN=1) and build. Use Makefile_for_VSC when using the Cluster and Makefile_for_local when building locally. Optionally OPENCV=1 could be used for automated creation of graphs: mAP for validation data and loss for training data, but see [issue #30](https://github.com/boku-ilen/darknet/issues/30). For using VSC for this project see: [VSC quick start](https://github.com/boku-ilen/darknet/wiki/VSC-quick-start). If compiling locally, consider redirecting the command output to a text file.

2. Add:
* images for training in `data/retour/training`
* text-files for training images (for each image and one for the list of images) `in data/retour/training`
* images for validation in `data/retour/validation`
* text-files for validation images (for each image and one for the list of images) `in data/retour/validation`
* if needed, images for test `data/retour/test`
* text-files for test images (for each image and one for the list of images) `in data/retour/test`

3. If needed, change the structure of the neural network `in cfg/yolov3-retour.cfg` (e.g. number of classes, number of filters, max batches)

4. For understanding the parameters see: [AlexeyAB/darknet/wiki](https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-%5Bnet%5D-section) and [AlexyAB/darknet/how-to-train](https://github.com/boku-ilen/darknet#how-to-train-to-detect-your-custom-objects)

5. Set paths and number of classes in `data/retour.data`

6. Set labels in `data/retour.name`, each label in a new line

7. Download convolutional [weights](https://pjreddie.com/media/files/darknet53.conv.74) that are pre-trained on Imagenet into the main folder

8. Start training: `./darknet detector train data/retour.data cfg/yolov3-retour.cfg darknet53.conv.74 -map`

9. Continue training with `./darknet detector train data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -map`

10. Calculate validation set mAP for chosen weights generated while training: `./darknet detector map data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights`
* when using -map, validation set mAP is also showed in the training output (for every 100 iterations)
* weight are saved at least every 1000 iterations and additionally: best, last and final weights (can be generated as often as mAP for validation set - see above)
* for generating test or training set mAP change `retour.data` file, so that `valid = data/retour/test/retour_test.txt` or `valid = data/retour/training/retour_train.txt` and run the command above
* make sure to use validation set in `retour.data` file when training again

11. Test a single image: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights data/retour/validation/1-videoframe--1-1581942467057.png`

12. Test a list of images: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -dont_show -ext_output < data/retour/validation/retour_valid.txt > _list_imgs_results.txt`

* with the original repo each image was saved with the name "prediction". See [changes in source code](https://github.com/boku-ilen/darknet/commit/1f42fb78fee8e3e6d22109ec8b7133ca9a809fc5) which enabled saving images with their original names

* if getting an error loading a list of images to predict and txt file was created on windows, run `dos2unix textfilename.txt` to convert the file into unix format (especially to remove ^M which may cause problems)