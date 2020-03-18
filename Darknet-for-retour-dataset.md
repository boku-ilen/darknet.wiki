Using darknet for retour dataset:

1. Change Makefile if needed (default GPU=1 and CUDNN=1) and build. Use Makefile_for_VSC if using the Cluster.

2. Add:
images for training .\data\retour\
text-files for images (.txt) in .\data\retour\
retour_train.txt in .\data\

3. Start training: `./darknet detector train data/retour.data cfg/yolov3-retour.cfg darknet53.conv.74 -map`

4. Continue training with `./darknet detector train data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -map`

5. Show mAP for chosen weights generated with the training: `./darknet detector map data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights`

6. Test a single image: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights data/retour/validation/1-videoframe--1-1581942467057.png`

7. Test a list of images: `./darknet detector test data/retour.data cfg/yolov3-retour.cfg backup/yolov3-retour_best.weights -dont_show -ext_output < data/retour/validation/retour_valid.txt > _list_imgs_results.txt`


