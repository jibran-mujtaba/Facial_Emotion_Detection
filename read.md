# Facial Emotion Recognition  
A Deep Learning project to classify human facial expressions into multiple emotion categories using the **FER-2013 dataset**.

---

##  Project Overview

Facial Emotion Recognition (FER) is a popular Computer Vision task that aims to automatically detect human emotions from facial expressions. This project uses **TensorFlow/Keras** to train a deep learning model for recognizing **7 emotion classes**:

- 😄 **Happy**
- 😢 **Sad**
- 😡 **Angry**
- 😨 **Fear**
- 😲 **Surprise**
- 😐 **Neutral**
- 😖 **Disgust**

---

##  Dataset

We use the **FER-2013** dataset, originally released for the ICML 2013 Challenges in Representation Learning.

-  **Size:** ~35,000 grayscale 48×48 images  
-  **Classes:** 7 emotion categories  
-  **Source:** [Kaggle FER-2013 Dataset](https://www.kaggle.com/datasets/msambare/fer2013)

## Model Architecture (Baseline CNN)

The initial model is a custom CNN trained from scratch.

 Conv2D + MaxPooling layers

 Flatten + Dense layers for classification

 Activation: ReLU (hidden), Softmax (output)

 Loss: Sparse Categorical Crossentropy

 Optimizer: Adam

## Training

Epochs: 20

Batch Size: 32

Framework: TensorFlow 2.x / Keras

## Training Log (Summary)
Epoch	Train Acc	Val Acc	Train Loss	Val Loss
1	    0.26	    0.42	1.78	    1.50
5	    0.52	    0.53	1.25	    1.22
10	    0.60	    0.56	1.05	    1.17
15	    0.65	    0.57	0.90	    1.19
20	    0.70	    0.57	0.77	    1.30

Final Training Accuracy: 69.88%
Final Validation Accuracy: 56.60%

Next Steps (Improvement Plan)

To improve accuracy to ≥ 70%, the following techniques will be applied:

Transfer Learning (e.g., MobileNetV2, ResNet50) pretrained on ImageNet

Data Augmentation (flip, rotation, zoom, contrast)

Fine-tuning deeper layers

Class Balancing if necessary

Evaluate with confusion matrix & per-class metrics

## Acknowledgements

Dataset by Kaggle

TensorFlow/Keras team for their excellent deep learning libraries

ICML 2013 for the original FER challenge

📌 Author

 Jibran Mujtaba
 Data Scientist |  Deep Learning Enthusiast
 LinkedIn: http://www.linkedin.com/in/jibran-mujtaba-1434202b4/