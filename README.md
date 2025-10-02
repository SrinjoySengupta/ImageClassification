# ImageClassification
Classifying Images using CNN
# Fashion-MNIST Image Classification with CNNs

## Overview
This project implements CNNs to classify Fashion-MNIST images (28x28 grayscale, 10 classes). The workflow includes data preprocessing, model building, training, evaluation, and performance improvement techniques.

---

## Workflow
1. **Data Preparation:** Normalized images, reshaped for CNNs, split into training/validation sets, visualized samples and class distributions.  
2. **Baseline CNN:** 2 convolutional layers, max pooling, dense output; trained for 12 epochs, evaluated on test set.  
3. **Advanced Techniques:** Data augmentation, dropout, early stopping, and learning rate scheduling to improve generalization.  
4. **Evaluation:** Plotted training curves, confusion matrix, per-class accuracy, prediction confidence, ROC and precision-recall curves.  
5. **Model Reuse:** Saved and reloaded the model for reproducibility.

---

## Key Results
- Baseline CNN achieved ~88–90% test accuracy.  
- Data augmentation and dropout improved generalization.  
- Early stopping and LR scheduling stabilized training.  
- Per-class accuracy revealed weaker-performing classes.

---

## Conclusion
CNNs effectively classify Fashion-MNIST images. Techniques like augmentation, dropout, and learning rate scheduling enhance robustness. Visualizations provide insight into model strengths and areas for improvement, forming a solid pipeline for future image classification tasks.
