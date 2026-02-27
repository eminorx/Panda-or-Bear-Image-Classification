# 🐼 Panda or Bear Image Classification

In this project, I built a deep learning model to classify images as either Panda or Bear.

The goal was to practice image preprocessing, CNN architecture design, overfitting analysis, and transfer learning.

⸻

📂 Dataset
	•	Source: Kaggle – Panda or Bear Image Classification
	•	2 classes: Bears and Pandas
	•	Images resized to 224x224
	•	Batch size: 32

The dataset already had train and test folders.
Validation data was created from the training set using TensorFlow.

⸻

🧠 1. Custom CNN Model

First, I built a CNN using Keras Functional API:
	•	Rescaling layer (normalization)
	•	2 Conv2D + MaxPooling blocks
	•	Flatten layer
	•	Dense (128 units)
	•	Softmax output layer (2 classes)

The model trained very fast and reached 100% accuracy quickly.

However, this also showed clear overfitting, since both training and validation accuracy became perfect very early.

⸻

🛠 2. Reducing Overfitting

To make the model more stable, I applied:
	•	Data Augmentation (flip, rotation, zoom)
	•	Dropout
	•	L2 Regularization

After applying these techniques, training became more balanced and overfitting was reduced.

⸻

🚀 3. Transfer Learning (VGG16)

In the final part, I used a pretrained VGG16 model.

Steps:
	•	Loaded VGG16 with ImageNet weights
	•	Used it for feature extraction
	•	Added custom dense layers on top
	•	Then applied fine-tuning by unfreezing last layers

This approach also achieved very high test accuracy.

⸻

📊 Results

All models performed very well on the test dataset.

The project mainly demonstrates:
	•	Building a CNN from scratch
	•	Detecting overfitting
	•	Applying regularization techniques
	•	Using transfer learning
	•	Fine-tuning pretrained models

⸻

🛠 Technologies
	•	Python
	•	TensorFlow / Keras
	•	NumPy
	•	Matplotlib
	•	KaggleHub
	•	Google Colab

⸻

This project was created as part of my deep learning practice to better understand image classification workflows.
