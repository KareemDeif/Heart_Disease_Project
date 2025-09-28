# 🫀 Heart Disease Prediction Project

This project applies **Machine Learning** techniques to predict the presence of heart disease using the **UCI Heart Disease Dataset**.

## 📂 Project Structure
```
Heart_Disease_Project/
│── data/
│   ├── heart_disease.csv
│── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_pca_analysis.ipynb
│   ├── 03_feature_selection.ipynb
│   ├── 04_supervised_learning.ipynb
│   ├── 05_unsupervised_learning.ipynb
│   ├── 06_hyperparameter_tuning.ipynb
│── models/
│   ├── final_model.pkl
│── results/
│   ├── evaluation_metrics.txt
│── README.md
│── requirements.txt
│── .gitignore
```

## ⚙️ Steps in the Project
1. **Data Preprocessing**: Cleaning, encoding, and scaling the dataset.
2. **Dimensionality Reduction (PCA)**: Reducing dimensionality while preserving variance.
3. **Feature Selection**: Selecting the most important features using Random Forest, RFE, and Chi-Square test.
4. **Supervised Learning**: Applying Logistic Regression, Decision Trees, Random Forest, and SVM.
5. **Unsupervised Learning**: Clustering analysis using K-Means and Hierarchical clustering.
6. **Hyperparameter Tuning**: Optimizing model performance.
7. **Evaluation**: Comparing models with accuracy, precision, recall, F1-score, and AUC.

## 📊 Results
Model performances are stored in `results/evaluation_metrics.txt`.


## 🛠 Requirements
Install dependencies with:
```bash
pip install -r requirements.txt
```

## 👨‍💻 Author
Developed by Kareem Ayman, Computer Science Student.
