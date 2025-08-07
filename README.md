# Braille Detector
# Overview
It is a program that is able to identify any of the 26 characters of the braille script
# Description
i used the NVIDIA Jetson Orin Nano and connected it to my computer. Iupdated my Jetson Orin Nano 3 times to enable it to work well. It uses detectnet to identify any of the 26 characters of the braille script alphabet. When run the corresponding english alphabet is displayed
# Files
- Dataset
   - train
   - test
   - val
# Setup
pip install ultralytics
yolo task=classify mode=train model=yolov8n-cls.pt data=dataset epochs=50 imgz=224 
yolo task=classify mode=val model=runs/classify/train3/weights/best.pt data=/path/to/your/dataset 
yolo task=classify mode=predict model=...best.pt source=/path/to/test/images 
yolo export model=...best.pt format=onnx  
