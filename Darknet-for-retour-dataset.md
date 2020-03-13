Using darknet for retour dataset:

1. Change Makefile if needed (default GPU=1 and CUDNN=1) and build. Use Makefile_for_VSC if using the Cluster.

2. Add:
images for training .\data\retour\
text-files for images (.txt) in .\data\retour\
retour_train.txt in .\data\

3. Start training: ./darknet detector train ./data/retour.data ./cfg/yolov3-retour.cfg darknet53.conv.74 -map
4. Test a single image: ./darknet detector test ./data/retour.data ./cfg/yolov3-retour.cfg ./backup/yolov3-retour_best.weights ./data/retour/validation/1-videoframe--1-1581942578454.png


