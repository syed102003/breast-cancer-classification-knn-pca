# breast-cancer-classification-knn-pca
Breast Cancer Classification using K-Nearest Neighbors (KNN) and PCA for dimensionality reduction. Includes complete EDA, visualizations, PCA 3D plot, and accuracy comparison before and after PCA.

🧬 Breast Cancer Classification using KNN & PCA

Breast Cancer Classification using K-Nearest Neighbors (KNN) and Principal Component Analysis (PCA) for dimensionality reduction. Includes complete EDA, visualizations, 3D PCA plot, and accuracy comparison before and after PCA.

📂 Project Highlights

Complete Exploratory Data Analysis (EDA)

Visualizations: countplot, pairplot, heatmap

Machine learning with KNN

PCA for dimensionality reduction

3D scatter plot of PCA components

Accuracy comparison before & after PCA

Clean and modular code

🔧 Installation

Clone the repository:

git clone https://github.com/syed102003/breast-cancer-classification-knn-pca.git
cd breast-cancer-classification-knn-pca


Install dependencies:

pip install -r requirements.txt


Run the project:

python src/main.py

📊 Results

Accuracy Before PCA (Original Data): ~0.923
Accuracy After PCA (3 Components): ~0.923

Accuracy may vary slightly depending on train-test split.

📸 Visualizations

Save plots in images/ folder:

Target Distribution → images/countplot.png

Pairplot → images/pairplot.png

Correlation Heatmap → images/heatmap.png

3D PCA Visualization → images/pca_3d.png

🧠 Methodology

Data Loading

Dataset from sklearn.datasets.load_breast_cancer()

EDA

Dataset shape, feature info, statistics

Target distribution & missing values

Visualization

Countplot, pairplot, correlation heatmap

Model 1 — KNN on Original Data

n_neighbors=3

PCA

Standardize features

Reduce to 3 principal components

Visualize in 3D

Model 2 — KNN After PCA

Trained on reduced features

🧪 Model Performance
Model	Features	Accuracy
KNN (Original Data)	30	92.3%
KNN (PCA Reduced Data)	3	92.3%
📌 Conclusion

KNN performs well with 92% accuracy.

PCA reduces features from 30 → 3 while keeping accuracy the same.

Dataset is clean and balanced, suitable for ML models.

Demonstrates EDA, visualization, KNN modeling, PCA, and evaluation.

🧰 Technologies Used
Tool	Purpose
Python	Main programming
NumPy	Numerical computing
Pandas	Data handling
Matplotlib	Plotting
Seaborn	Visualization
scikit-learn	ML algorithms, PCA, KNN
🧑‍💻 Author

Syed Abdul Manan – AI/ML Student | ML Practitioner | Research Enthusiast

⭐ Contribute

Feel free to fork this repo and submit a pull request!
