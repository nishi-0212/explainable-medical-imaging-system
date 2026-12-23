# 🧬 Explainable Medical Imaging System (MedXplain)

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![CV](https://img.shields.io/badge/CV-Medical%20Imaging-green)
![XAI](https://img.shields.io/badge/XAI-Grad--CAM%2B%2B-blueviolet)
![Models](https://img.shields.io/badge/Models-ResNet50%20%7C%20VGG16%20%7C%20EfficientNet-red)

**MedXplain** detects **Alzheimer's disease, glaucoma and pneumonia** from medical images, and shows *why* a model made each prediction using Explainable AI (XAI) heatmaps.

> ⚠️ A research project. Not for clinical use.

---

## 📌 Overview

One workflow applied to three imaging domains, each trained and evaluated separately:

| Disease | Imaging | Notebook |
|---|---|---|
| Alzheimer's disease (4 classes) | MRI | `Alzheimer's_disease_detection_with_XAI.ipynb` |
| Glaucoma | Fundus images | `Glaucoma_detection_with_XAI.ipynb` |
| Pneumonia | Chest X-rays | `Pneumonia_detection_with_XAI.ipynb` |

---

## ✨ Features

- **Transfer learning** with ResNet50, VGG16 and EfficientNet backbones
- **Five XAI techniques**: Grad-CAM++, Score-CAM, Saliency Maps, SmoothGrad and Occlusion Sensitivity
- **Side-by-side heatmaps** to compare what each technique highlights
- **Class-imbalance handling** and data augmentation

---

## 🧠 How It Works

```
Medical Image → Preprocessing → CNN (transfer learning) → Predicted class + probability
                                        │
                                        ▼
                 Grad-CAM++ · Score-CAM · Saliency · SmoothGrad · Occlusion → Heatmaps
```

---

## 📊 Results

Test-set results recorded in the notebooks:

| Task | Accuracy | Test images |
|---|---|---|
| Alzheimer's (4 classes) | 90.6% | 2,304 |
| Pneumonia (ResNet50) | 92.5% | 624 |
| Pneumonia (EfficientNetB0) | 90% | 624 |
| Glaucoma (VGG16) | 84.5% | 148 |

---

## 📈 Dataset

- **Pneumonia (chest X-ray):** [Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- **Glaucoma (fundus images):** [Kaggle](https://www.kaggle.com/datasets/sshikamaru/glaucoma-detection)
- **Alzheimer's disease (MRI):** [Kaggle](https://www.kaggle.com/datasets/lukechugh/best-alzheimer-mri-dataset-99-accuracy)

---

## 🚀 Run Locally

```bash
git clone https://github.com/nishi-0212/explainable-medical-imaging-system.git
cd explainable-medical-imaging-system
pip install -r requirements.txt
jupyter notebook
```

Download the dataset for the notebook you want to run and update the dataset paths, which point to Kaggle/Colab locations. A GPU is recommended.

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### 🧠 Machine Learning & Deep Learning
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn&logoColor=white)

### 👁️ Computer Vision
![ResNet50](https://img.shields.io/badge/ResNet50-success)
![VGG16](https://img.shields.io/badge/VGG16-success)
![EfficientNet](https://img.shields.io/badge/EfficientNet-success)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

### 🔍 Explainable AI (XAI)
![Grad-CAM++](https://img.shields.io/badge/Grad--CAM%2B%2B-lightgrey)
![Score-CAM](https://img.shields.io/badge/Score--CAM-teal)
![Saliency Maps](https://img.shields.io/badge/Saliency%20Maps-purple)
![SmoothGrad](https://img.shields.io/badge/SmoothGrad-9cf)
![Occlusion](https://img.shields.io/badge/Occlusion-grey)

### 📊 Data & Storage
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-purple?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-yellow)
![Seaborn](https://img.shields.io/badge/Seaborn-lightblue)

### 🧰 Tools & Deployment
![Jupyter](https://img.shields.io/badge/Jupyter-orange?logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-grey?logo=googlecolab&logoColor=white)

---

*Illuminating the Black Box of Medical AI*
