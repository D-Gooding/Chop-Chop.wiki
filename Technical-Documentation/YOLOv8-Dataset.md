## General
- YOLO - You Only Look Once, they predict every object in the image with one forward pass (one "look")
- YOLOv8 is pretrained on datasets such as COCO and ImageNet.
- COCO is the "Common Objects in COntext", it uses 330k images (of which 200k are labeled) with 80 objects per image to recognise 1.5million trained objects.
- (330000*80)/1500000 = 17.6 average images per object
- ImageNet has a dataset of 80,000 individual objects each averaging 1000 human-annotated images per object. In 2023 it is estimated to have over 14million annotated images.
- 14000000/80000 = 17.5 average images per object
- Both data sets set the same objective of covering large amounts of images with low depth to create a framework that is quick to learn new images.
- Better for training more obscure datasets as it can learn quickly, rather than rely on a very in depth collection of pre-trained images.

## Pros for YOLOv8
- Fastest and most accurate form of YOLO, released January 2023 means it is cutting edge for personal image training.
- YOLOv8 scores 0.62 on a mAP50 (mean average precision over 50%) versus YOLOv5 score of 0.58
- Use of Mosaic Data Augmentation stiches images together when training to reduce performance stress allowing faster training on personal machines.
- Use of two large pre-trained datasets behind YOLOv8 allows it to quickly understand new images with smaller model sizes and allows training on single GPUs.
- Very accurate at detecing segments of an object in an image. MAP (Mean average precision) in segmentation detection is 44% higher than competitor Detectron2 on COCO.

## How YOLOv8 trains
- YOLOv8 is a group of convolutional neural networks models that are created and trained using PyTorch.
- 3 types of models (Classification, Detection and Segmentation) with 5 different sizes (Nano, Small, Medium, Large and Huge).
- Training initialised for 1000 epochs, default patience parameter set to 50 so if there is no improvements in the last 50 epochs the training stops early.
- Device 0 = GPU, Device 1 = CPU.
- SavePeriod default at 10, data is only saved every 10 epochs.
- If very tolerant to False Negatives and highly intolerant to False Positives then train/tune the model using Precision.
- If very tolerant to False Positives and highly intolerant to False Negatives then train/tne the model using Recall.