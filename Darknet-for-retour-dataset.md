Using darknet for retour dataset (default configuration for one class):

1. Change Makefile if needed (default GPU=1 and CUDNN=1) and build. Use Makefile_for_VSC when using the Cluster and Makefile_for_local when building locally

2. Add:
* images for training in `data\retour\training`
* text-files for training images (for each image and one for the list of images) `in data\retour\training`
* images for validation in `data\retour\validation`
* text-files for validation images (for each image and one for the list of images) `in data\retour\validation`

3. If needed, change the structure of the neural network (e.g. number of classes, number of filters, max batches)

4. For understanding the parameters see: [AlexeyAB/darknet/wiki](https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-%5Bnet%5D-section) and [AlexyAB/darknet/how-to-train](https://github.com/boku-ilen/darknet#how-to-train-to-detect-your-custom-objects)

5. Set paths and number of classes in `data/retour.data`

6. Set labels in `data/retour.name`, each label in a new line

7. Start training: `./darknet detector train data/retour.data cfg/yolov3-retour.cfg darknet53.conv.74 -map`

8. Continue training with `./darknet detector train data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -map`

9. Show mAP for chosen weights generated with the training: `./darknet detector map data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights`

10. Test a single image: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights data/retour/validation/1-videoframe--1-1581942467057.png`

11. Test a list of images: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -dont_show -ext_output < data/retour/validation/retour_valid.txt > _list_imgs_results.txt`