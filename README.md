# Global Wheat Detection with YOLOv8

This project uses YOLOv8 to detect wheat objects in images. The dataset is from the Kaggle Global Wheat Detection competition.


## Project Structure

```
├── wheat_detection.ipynb   
├── requirements.txt       
└── README.md
```


## Requirements
See requirements.txt


## Dataset
Download dataset from Kaggle Global Wheat Detection(https://www.kaggle.com/competitions/global-wheat-detection/data).


## What I Did

1. Convert CSV annotations to YOLO format
2. Split dataset into train (80%) and validation (20%)
3. Run baseline using COCO-pretrained YOLOv8n
4. Fine-tune YOLOv8n for 50 epochs (early stopping = 10)
5. Evaluate and visualize results


## How to Run

1. Install dependencies
```
pip install -r requirements.txt
```
2. Run wheat-yolov8-fixed.ipynb


## Results

The model achieved an mAP50 of 0.943, indicating strong detection performance. The mAP50-95 is 0.557, suggesting there is still room for improvement in bounding box localization.



