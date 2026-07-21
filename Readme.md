# 🚗 Vehicle Brand Recognition using CNN, SVM & YOLOv5

> **A comparative computer vision project evaluating traditional machine learning and deep learning approaches for vehicle brand recognition using a custom image dataset.**

---

## 📖 Overview

Vehicle recognition plays an important role in modern intelligent transportation systems, autonomous driving, surveillance, and traffic monitoring. Different computer vision algorithms have different strengths depending on the task, dataset size, and computational resources.

This project compares **three popular approaches** for recognizing vehicle brands from images:

* **Support Vector Machine (SVM)** — Classical Machine Learning
* **Convolutional Neural Network (CNN)** — Deep Learning Image Classification
* **YOLOv5** — Real-Time Object Detection

The objective is to evaluate each model under the same dataset and compare their performance in terms of classification capability, detection accuracy, computational complexity, and practical usability.

---

## 🎯 Objectives

* Build a custom vehicle image dataset.
* Train three different recognition models.
* Compare classical and deep learning approaches.
* Evaluate performance using common computer vision metrics.
* Analyze strengths and weaknesses of each method.

---

## 🖼️ Dataset

A custom dataset was manually collected from publicly available internet sources.

### Vehicle Brands

* Audi
* Bentley
* Ferrari
* Volkswagen (VW)

### Dataset Summary

| Property      | Value                                            |
| ------------- | ------------------------------------------------ |
| Images        | ~400                                             |
| Classes       | 4                                                |
| Image Formats | JPG / PNG                                        |
| Collection    | Manually collected                               |
| Annotation    | Folder labels (CNN/SVM), Bounding Boxes (YOLOv5) |

### Data Split

| Set        | Ratio |
| ---------- | ----- |
| Training   | 70%   |
| Validation | 15%   |
| Test       | 15%   |

---

## 🧹 Data Preprocessing

Each model requires a different preprocessing pipeline.

| Model  | Input Size | Processing                 |
| ------ | ---------- | -------------------------- |
| CNN    | 128×128    | Normalization              |
| SVM    | 64×64      | Flattening + Vectorization |
| YOLOv5 | 960×960    | Bounding Box Annotation    |

---

# 🧠 Models

---

## 1️⃣ Convolutional Neural Network (CNN)

A lightweight CNN architecture was implemented using **TensorFlow/Keras**.

### Architecture

```
Input
   │
Conv2D (16)
   │
MaxPooling
   │
Conv2D (32)
   │
MaxPooling
   │
Flatten
   │
Dense (64)
   │
Softmax Output
```

### Training Configuration

| Parameter  | Value                    |
| ---------- | ------------------------ |
| Framework  | TensorFlow               |
| Optimizer  | Adam                     |
| Loss       | Categorical Crossentropy |
| Epochs     | 10                       |
| Batch Size | 4                        |

### Advantages

* Automatic feature extraction
* High classification accuracy
* Simple architecture
* Fast convergence

### Limitations

* Possible overfitting due to limited dataset size

---

## 2️⃣ Support Vector Machine (SVM)

A classical machine learning classifier built using **Scikit-Learn**.

### Pipeline

```
Image
   │
Resize (64×64)
   │
Tensor
   │
Flatten
   │
Linear SVM
   │
Prediction
```

### Frameworks

* Scikit-Learn
* TorchVision
* PyTorch

### Advantages

* Low computational cost
* Fast training
* Effective on small datasets

### Limitations

* Limited feature representation
* Performance decreases with visually complex data

---

## 3️⃣ YOLOv5

YOLOv5 was trained for **real-time vehicle detection**.

Unlike CNN and SVM, YOLO predicts both:

* Object location
* Vehicle class

### Configuration

| Parameter  | Value        |
| ---------- | ------------ |
| Model      | YOLOv5 Large |
| Epochs     | 150          |
| Batch Size | 32           |
| Resolution | 960×960      |

### Evaluation Metrics

* Precision
* Recall
* mAP@0.5
* mAP@0.5:0.95

### Advantages

* Real-time inference
* Object localization
* Excellent detection performance
* Production-ready architecture

### Limitations

* Higher computational cost
* GPU recommended

---

# 📊 Performance Comparison

| Metric       | CNN                   | SVM     | YOLOv5            |
| ------------ | --------------------- | ------- | ----------------- |
| Accuracy     | **100%** (Validation) | **67%** | Precision **89%** |
| Recall       | —                     | —       | **81%**           |
| F1 Score     | ~1.00                 | 0.44    | —                 |
| mAP@0.5      | —                     | —       | **0.86**          |
| mAP@0.5:0.95 | —                     | —       | **0.63**          |
| Real-Time    | ❌                     | ❌       | ✅                 |
| GPU Required | Medium                | Low     | High              |

---

# 📈 Results

## CNN

✅ Highest classification accuracy

✅ Stable learning process

⚠ Small dataset may cause overfitting

---

## SVM

✅ Fast

✅ Lightweight

✅ Easy to train

⚠ Lower performance on complex visual patterns

---

## YOLOv5

✅ Best real-world solution

✅ Detects and localizes vehicles

✅ Suitable for intelligent transportation systems

✅ Highest practical usability

---

# 🏆 Conclusion

The comparison clearly demonstrates that **model selection should depend on the application scenario.**

| Use Case                     | Recommended Model |
| ---------------------------- | ----------------- |
| Image Classification         | CNN               |
| Real-Time Detection          | YOLOv5            |
| Lightweight CPU Applications | SVM               |

Although CNN achieved perfect validation accuracy, YOLOv5 provides a more practical solution for real-world computer vision applications because it performs both localization and classification simultaneously.

---

# 🛠 Technologies

* Python
* TensorFlow / Keras
* PyTorch
* TorchVision
* Scikit-Learn
* YOLOv5
* NumPy
* Matplotlib
* Google Colab

---

# 📁 Project Structure

```
Vehicle-Brand-Recognition/
│
├── cnn/
│   └── cnn.py
│
├── svm/
│   └── svm.py
│
├── yolo/
│   └── yolo_v5.py
│
├── report/
│   └── Pattern_Recognition_Report.pdf
│
├── presentation/
│   └── Pattern_Recognition_Presentation.pdf
│
├── results/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# 🚀 Future Improvements

* Transfer Learning (ResNet, EfficientNet)
* Vision Transformer (ViT)
* Hyperparameter Optimization
* Data Augmentation
* Explainable AI (Grad-CAM, SHAP)
* Larger and More Diverse Dataset
* Flask/FastAPI Deployment
* Docker Support

---

# 📚 References

* Ultralytics YOLOv5
* TensorFlow
* PyTorch
* Scikit-Learn
* Google Colab

---

# 👨‍💻 Authors

**Eray Dündar**

Computer Engineering Student

Biruni University

---

**Burak Tuğrul Aşık**

Computer Engineering Student

Biruni University

---

# 📄 License

This project is released under the **MIT License**.

---

## ⭐ If you found this project useful, consider giving it a star!
