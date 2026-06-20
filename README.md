<img width="1044" height="583" alt="preprocessing" src="https://github.com/user-attachments/assets/3bb83dd7-6d9f-42ca-9b17-33e932ff2902" /># 🩺 Explainable Deep Learning for Early Melanoma Detection Using Dermoscopic Images

##  Overview

Melanoma is one of the most aggressive forms of skin cancer, where early diagnosis significantly increases survival rates. However, traditional diagnosis depends heavily on dermatologist expertise and visual examination, making the process subjective and prone to variability.

This project presents an Explainable Artificial Intelligence (XAI) framework for automated melanoma detection using dermoscopic images. A customized Xception-based deep learning architecture was developed and evaluated through three progressive experimental phases. The study investigates model performance on two independent datasets, followed by dataset merging and optimization using Optuna and AdamW to improve generalization and classification performance.

In addition to achieving high predictive performance, the framework integrates multiple Explainable AI techniques to provide transparent and clinically interpretable predictions.

---

#  Research Objectives

* Develop an accurate melanoma classification system using deep learning.
* Evaluate model performance across different dermoscopic datasets.
* Improve model generalization through dataset merging.
* Reduce overfitting using advanced optimization techniques.
* Enhance interpretability using Explainable AI methods.
* Build a reliable and clinically explainable decision-support framework.

---

#  Datasets

## Dataset 1 — Melanoma Cancer Dataset

* Classes:

  * Benign
  * Malignant
* Image Size: 224 × 224

Dataset Source:

https://www.kaggle.com/datasets/bhaveshmittal/melanoma-cancer-dataset

---

## Dataset 2 — Melanoma Skin Cancer Dataset

* Classes:

  * Benign
  * Malignant
* Image Size: 224 × 224

Dataset Source:

https://www.kaggle.com/datasets/hasnainjaved/melanoma-skin-cancer-dataset-of-10000-images

---

#  Data Preprocessing

A comprehensive preprocessing pipeline was applied to improve image quality and remove visual artifacts that could negatively impact model performance.

### Applied Techniques

* Hair Removal
* Artifact Removal
* Contrast Enhancement
* Median Filtering
* Image Normalization
* Image Resizing (224×224)

###  Preprocessing Pipeline

<img width="1044" height="583" alt="preprocessing" src="https://github.com/user-attachments/assets/4347d849-c1e6-4ce6-85af-4f6da23e362b" />


---

#  Data Augmentation

To improve model robustness and reduce overfitting, online augmentation techniques were applied during training:

* Horizontal Flip
* Rotation
* Zoom
* Brightness Adjustment

---

#  Proposed Model Architecture

The proposed framework is based on a pretrained Xception network used as a feature extractor, followed by custom classification layers.

### Architecture Pipeline

Input Image
→ Preprocessing
→ Data Augmentation
→ Xception Backbone
→ Global Average Pooling
→ Batch Normalization
→ Dense Layer
→ Swish Activation
→ Dropout
→ Softmax Classification

### 📷 Architecture Diagram

<img width="834" height="911" alt="Proposed Model Architecture" src="https://github.com/user-attachments/assets/43dae8e3-fa65-4239-9736-16c70af94ee2" />


---

#  Experimental Design

The study was conducted in three sequential phases to evaluate baseline performance and measure the impact of optimization techniques.

---

# Phase 1 — Dataset 1 Evaluation

The first experiment evaluated the proposed Xception-based architecture on Dataset 1 using the baseline training configuration.

### Training Configuration

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Early Stopping
* Data Augmentation Enabled

## Results

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 93.30% |
| Precision | 93.50% |
| Recall    | 93.50% |
| F1-Score  | 93.00% |

## Class-wise Performance

| Class     | Precision | Recall | F1-Score |
| --------- | --------- | ------ | -------- |
| Benign    | 0.93      | 0.94   | 0.93     |
| Malignant | 0.94      | 0.93   | 0.93     |

### 📷 Results Visualization

<img width="651" height="555" alt="confusion_matrix" src="https://github.com/user-attachments/assets/152ed336-12df-49be-b9d3-4428269a51cc" />



---

# Phase 2 — Dataset 2 Evaluation

The second experiment assessed model performance on a different dataset while preserving the same baseline configuration.

### Training Configuration

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Early Stopping
* Data Augmentation Enabled

### Results

| Metric   | Value  |
| -------- | ------ |
| Accuracy | 90.90% |
| AUC      | 95.49% |
| F1-Score | 90.89% |

### Class-wise Performance

| Class     | Precision | Recall | F1-Score |
| --------- | --------- | ------ | -------- |
| Benign    | 0.89      | 0.94   | 0.91     |
| Malignant | 0.94      | 0.88   | 0.91     |

### 📷 Results Visualization

<img width="615" height="522" alt="confusion matrix dataset2" src="https://github.com/user-attachments/assets/e88a0127-b429-4df8-a621-1fa14cb4c013" />

<img width="1277" height="357" alt="dataset 2" src="https://github.com/user-attachments/assets/9ca70db0-3bcc-407b-9730-ad10f78d84cc" />

---

# Phase 3 — Dataset Merging and Optimization

After evaluating both datasets independently, a final experiment was conducted using a merged dataset to improve diversity and model generalization.

## Dataset Merging Strategy

The two datasets were combined to expose the model to a broader range of:

* Skin tones
* Lesion morphologies
* Imaging conditions
* Benign and malignant patterns

Benefits include:

* Reduced dataset-specific bias
* Improved robustness
* Better generalization
* Enhanced real-world applicability

---

## Hyperparameter Optimization Using Optuna

To improve model performance, Optuna was employed as an automated hyperparameter optimization framework.

Unlike traditional manual tuning, Optuna utilizes Bayesian Optimization through the Tree-structured Parzen Estimator (TPE) sampler to efficiently explore the hyperparameter search space.

### Optimized Parameters

* Learning Rate
* Dropout Rate
* Dense Layer Size

### Optimization Workflow

Define Objective Function
→ Optuna TPE Sampler
→ Generate Candidate Parameters
→ Train Model
→ Evaluate Validation Performance
→ Prune Unpromising Trials
→ Select Best Hyperparameters

## AdamW Optimizer

The final optimized model replaced the standard Adam optimizer with AdamW.

AdamW decouples weight decay from gradient updates, allowing more effective regularization and improved generalization performance.

### Benefits

* Better Regularization
* Reduced Overfitting
* Improved Generalization
* More Stable Convergence

---

## Final Optimized Results

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 95.99% |
| AUC       | 99.18% |
| F1-Score  | 95.99% |
| Precision | 96.00% |
| Recall    | 96.00% |

### Class-wise Performance

| Class     | Precision | Recall | F1-Score |
| --------- | --------- | ------ | -------- |
| Benign    | 0.96      | 0.96   | 0.96     |
| Malignant | 0.96      | 0.96   | 0.96     |

### 📷 Results Visualization

<img width="1600" height="400" alt="after merging" src="https://github.com/user-attachments/assets/ce6910ed-898a-4d02-96e8-4d15e204d2e1" />

<img width="900" height="750" alt="confusion_matrix after merge" src="https://github.com/user-attachments/assets/2ee5b9dd-a890-4cab-bd7f-cd9d797a99c5" />


---

#  Performance Comparison

| Experiment | Dataset        | Optimization   | Accuracy | AUC    | F1-Score |
| ---------- | -------------- | -------------- | -------- | ------ | -------- |
| Phase 1    | Dataset 1      | No             | 91.85%   | —      | 91.86%   |
| Phase 2    | Dataset 2      | No             | 90.90%   | 95.49% | 90.89%   |
| Phase 3    | Merged Dataset | Optuna + AdamW | 95.99%   | 99.18% | 95.99%   |

The results demonstrate that dataset merging combined with automated hyperparameter optimization significantly improved overall performance and model generalization.

---

#  Explainable Artificial Intelligence (XAI)

To enhance transparency and clinical trust, five Explainable AI techniques were integrated and analyzed.

## Grad-CAM

Highlights lesion regions responsible for the model's prediction using gradients from the final convolutional layer.

## Grad-CAM++

An improved version of Grad-CAM capable of better localizing multiple important regions.

## LIME

Provides local explanations by perturbing image regions and measuring their effect on model predictions.

## Integrated Gradients

Computes feature attribution by accumulating gradients from a baseline image to the input image.

## Occlusion Sensitivity

Measures the impact of image regions by systematically masking portions of the image and observing prediction changes.

### 📷 XAI Comparison

<img width="1977" height="1190" alt="output" src="https://github.com/user-attachments/assets/27f8ea6e-bfbc-4efe-b7a5-fd3ea521d10e" />


---

#  Key Contributions

* Developed a customized Xception-based melanoma classification framework.
* Evaluated model performance on two independent melanoma datasets.
* Merged datasets to improve diversity and generalization.
* Applied Bayesian hyperparameter optimization using Optuna.
* Integrated AdamW optimization for improved regularization.
* Compared five Explainable AI methods:

  * Grad-CAM
  * Grad-CAM++
  * LIME
  * Integrated Gradients
  * Occlusion Sensitivity
* Built an interpretable melanoma detection framework suitable for clinical decision-support applications.

---

#  Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Scikit-Learn
* Matplotlib
* Optuna
* TensorFlow Explain
* Google Colab
* NVIDIA Tesla T4 GPU

---

#  Research Reference

Scientific Reports (2025)

**Explainable Deep Learning for Early Melanoma Detection Using Dermoscopic Images**

