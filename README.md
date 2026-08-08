Study of Brain Tumor Detection and Classification Using CNN Model

A B.Tech CSE final-year academic project that uses Deep Learning and Transfer Learning with VGG16 to classify brain MRI images into four categories: Glioma, Meningioma, Pituitary Tumor and No Tumor.

Project Overview
The project uses a Kaggle Brain Tumor MRI dataset containing 7023 MRI images divided into training and testing sets. Images are resized to 128×128 pixels, normalized and augmented using brightness and contrast adjustments before being processed by the VGG16-based model.

The trained model achieved approximately 96% test accuracy and was evaluated using a classification report, confusion matrix and ROC-AUC analysis.

Technologies Used
- Python
- TensorFlow / Keras
- VGG16
- NumPy
- Scikit-learn
- PIL
- Matplotlib
- Seaborn
- Jupyter Notebook
- Flask

Model
VGG16 Transfer Learning
- Image size: 128 × 128
- Pre-trained ImageNet weights
- Frozen VGG16 base with selected final layers fine-tuned
- Flatten + Dropout + Dense layers
- 4-class Softmax output
- Adam optimizer
- 5 training epochs :contentReference

Classification Classes
Glioma
Meningioma
No Tumor
Pituitary

Project Workflow
MRI Dataset
    ↓
Image Preprocessing & Augmentation
    ↓
Label Encoding
    ↓
VGG16 Transfer Learning
    ↓
Model Training
    ↓
Model Evaluation
    ↓
Flask Deployment
    ↓
MRI Prediction
