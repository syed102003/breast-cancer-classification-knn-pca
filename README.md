# breast-cancer-classification-knn-pca
Breast Cancer Classification using K-Nearest Neighbors (KNN) and PCA for dimensionality reduction. Includes complete EDA, visualizations, PCA 3D plot, and accuracy comparison before and after PCA.

🧬 Breast Cancer Classification using KNN & PCA
# Breast Cancer Classification using KNN & PCA

This project uses the **Breast Cancer Wisconsin Dataset** to classify tumors as **malignant** or **benign** using **K-Nearest Neighbors (KNN)** and **Principal Component Analysis (PCA)** for dimensionality reduction.

---

## Dataset

- **Source:** `sklearn.datasets.load_breast_cancer()`
- **Samples:** 569  
- **Features:** 30  
- **Target Classes:** 0 = Malignant, 1 = Benign

---

## Libraries Used

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- scikit-learn

---

## Results

- **Accuracy on Original Data (30 features):** 92.3%  
- **Accuracy after PCA (3 features):** 92.3%  

> Accuracy may vary slightly depending on train-test split.

---

## Conclusion

- KNN performs well on this dataset with **high accuracy**.  
- PCA reduces the number of features from **30 → 3** while maintaining the same accuracy.  
- Dimensionality reduction simplifies the dataset without losing predictive power.

