# 🍎 Fruit Freshness Classification Using Deep Learning

A comparative deep learning study for classifying fresh and rotten fruits using image preprocessing, data augmentation, transfer learning, attention mechanisms, ensemble learning, explainable AI, statistical evaluation, and cross-validation.

## 📌 Project Overview

This project focuses on automatically identifying fruit freshness from images using deep learning techniques.

The dataset contains six classes representing fresh and rotten versions of three fruit categories: apples, bananas, and oranges.

Multiple deep learning architectures and experimental approaches are explored to compare their classification performance. The study also investigates attention mechanisms, feature-fusion ensemble learning, model explainability, statistical evaluation, and cross-validation.

The project includes the following approaches:

- VGG16
- ResNet50
- EfficientNetB0
- DenseNet121
- VGG16 with Attention
- Feature-Fusion Ensemble Learning
- ShuffleNetV2 with Multi-Head Self-Attention
- Grad-CAM Explainability
- 5-Fold Cross-Validation

## 📂 Dataset Information

**Dataset:** Fruits Fresh and Rotten for Classification

The dataset contains six classes:

| Fresh Fruits | Rotten Fruits |
|---|---|
| Fresh Apples | Rotten Apples |
| Fresh Banana | Rotten Banana |
| Fresh Oranges | Rotten Oranges |

The notebook uses Kaggle dataset access and separate training and testing directories.

### Dataset Distribution

**Keras Directory Generator:**

| Dataset | Images |
|---|---:|
| Training | 9,813 |
| Validation | 1,088 |
| Testing | 2,698 |
| Number of Classes | 6 |

**Separate 80/10/10 Split:**

| Dataset | Images |
|---|---:|
| Training | 8,720 |
| Validation | 1,090 |
| Testing | 1,091 |
| Total | 10,901 |

## ⚙️ Image Preprocessing

All images are resized to **224 × 224 pixels** before being passed to the deep learning models.

The preprocessing and augmentation pipeline is used to prepare images for model training and evaluation.

## 🧠 Deep Learning Approaches

The project investigates multiple architectures and experimental methods:

1. **Transfer Learning:** VGG16, ResNet50, EfficientNetB0, and DenseNet121.
2. **Attention Experiment:** VGG16 with an attention mechanism.
3. **Ensemble Learning:** Feature-fusion-based ensemble approach.
4. **Explainable AI:** Grad-CAM for visualizing model predictions.
5. **Attention-Based Architecture:** ShuffleNetV2 with Multi-Head Self-Attention.
6. **Cross-Validation:** 5-fold cross-validation for model evaluation.

## 📊 Evaluation and Analysis

The project includes comparative model evaluation, explainability analysis, statistical evaluation, and cross-validation.

Detailed experimental results and performance comparisons are documented in the project notebook.

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Scikit-learn
- Jupyter Notebook
- Kaggle

## 📁 Repository Structure

```text
Fruit-Freshness-Classification/
│
├── code/
│   └── fruite-freshness.ipynb
│
├── images/
│
├── Paper/
│
└── README.md
```

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/khadijaakteroishi-pixel/Fruit-Freshness-Classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Fruit-Freshness-Classification
   ```

3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook code/fruite-freshness.ipynb
   ```

4. Configure Kaggle dataset access according to the notebook instructions.

5. Run the notebook cells sequentially.

## 📓 Project Notebook

The complete implementation, preprocessing workflow, model experiments, and evaluation are available here:

[View Jupyter Notebook](code/fruite-freshness.ipynb)

## 👩‍💻 Author

**Khadija Akter Oishi**

CSE Student | Aspiring Data Scientist | Machine Learning | Deep Learning

- GitHub: [khadijaakteroishi-pixel](https://github.com/khadijaakteroishi-pixel)

---

*This project explores comparative deep learning approaches for automated fruit freshness classification.*