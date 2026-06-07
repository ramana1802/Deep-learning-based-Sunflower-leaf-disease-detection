# Sunflower Leaf Disease Detection using Deep Learning

A deep learning-based system to automatically detect and classify 
diseases in sunflower leaves using the lightweight DenseNet121 model.

## About the Project

Sunflower crops are highly vulnerable to various leaf diseases that 
can significantly reduce yield. Early and accurate detection of these 
diseases is crucial for farmers to take timely action.

This project uses **DenseNet121**, a lightweight and efficient 
convolutional neural network, to classify sunflower leaf images into 
healthy or diseased categories directly from images — no lab testing needed.

## Model Used

- **Model:** DenseNet121 (Dense Convolutional Network)
- **Why DenseNet121?**
  - Lightweight and fast
  - High accuracy with fewer parameters
  - Works well on small datasets
  - Uses dense connections to reuse features efficiently

## Dataset

 [Click here to view/download the Dataset](https://www.kaggle.com/datasets/weisibuluk/sunflower-disease-dataset)

The dataset contains sunflower leaf images categorized into:
- Fresh leaf
- Downy Mildew
- Gray Mold
- Leaf Scars
- Scelorotinia Rot
- Sunflower rust
- Powdery mildew

## ⚙️ Methodology

1. Images resized to **224×224 pixels** and normalized to [0,1]
2. **Data Augmentation** — flip, rotation, zoom, width/height shift
3. DenseNet121 base loaded with **frozen ImageNet weights**
4. Custom classification layers trained first, then full fine-tuning
5. Evaluated using Accuracy, Precision, Recall, and F1-Score
6. Output: **Disease class name + confidence score**
