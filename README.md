# Brain Tumor Classification Using Advanced ANN Models

This project focuses on brain tumor MRI classification using multiple deep learning architectures.

The objective of the project is to classify MRI brain images into four categories:
- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

## Models Used

The project compares different ANN and deep learning approaches:

1. Custom CNN  
2. EfficientNetB0 Transfer Learning  
3. Compact Vision Transformer (ViT)

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Seaborn
- OpenCV

## Project Workflow

1. Data preprocessing and augmentation
2. Model training and validation
3. Performance evaluation
4. Confusion matrix and classification report
5. Error analysis
6. Grad-CAM explainability visualization

## Best Model Performance

| Model | Test Accuracy |
|-------|---------------|
| Custom CNN | 42.3% |
| Compact ViT | 79.4% |
| EfficientNetB0 | 88.0% |

EfficientNetB0 achieved the best overall performance using transfer learning and pretrained feature extraction.

## Explainability

Grad-CAM visualization was used to highlight the MRI regions influencing model predictions and improve model interpretability.

## Dataset

Brain MRI image dataset containing four tumor classification categories.

## Author

Basel Saber
