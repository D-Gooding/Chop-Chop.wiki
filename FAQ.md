## Image recognition 

### Why use YOLOv8?
It provides fast and accurate object detection that is highly accessible for anyone to use. Version 8 is currently the latest version of Yolo and offers 0.62 on a mAP50 (mean average precision over 50%) versus YOLOv5 score of 0.58.

### How did we train?
We took lots of images whilst performing the recipe. At many angles and lighting conditions. Around 3000 images per recipe. 

These images were then uploaded to Roboflow. It allows for images to be assigned to people with a pre-defined set of annotation classes.

Finally, the model was trained using CUDA on one of our PCs. The weights generated were tested and then either more images were taken or annotations adjusted. 

