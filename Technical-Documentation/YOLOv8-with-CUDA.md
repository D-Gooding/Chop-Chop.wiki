## How to install
1. Install [this](https://developer.nvidia.com/cuda-11-8-0-download-archive) tool kit its version 11.8
NOTE: it is very important to install this first
2. Ensure you have install of Python 
3. Then run `pip install ultralytics` in the terminal

NOTES: if you find that training is not running on the GPU and either showing an error or computing on the CPU, it means that pytorch has not been complied with CUDA. To solve this run `pip uninstall torch torchvision` then reinstall `pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`. 

## How to train
This guide [here](https://blog.roboflow.com/how-to-train-yolov8-on-a-custom-dataset/) is very useful.

1. Export the dataset and download it as a zip to your PC
2. Then in your terminal run this command

   `yolo task=detect mode=train model=yolov8s.pt data={Location-Of-Dataset}/data.yaml epochs=100 imgsz=640 device=0`

3. And it should start to train (may take a bit of time depending on the system).

## Workflow 
![HowToTrainImages](uploads/f81c81ccbe04fd5bead709a39c58a9ef/HowToTrainImages.png)<details><summary>Click to expand</summary>

</details>