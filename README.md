# 🌸 Iris Flower Classification – Machine Learning Project

## 📌 Project Overview
The Iris dataset is a classic dataset in machine learning, consisting of 150 flower samples across three species:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

Each sample has 4 features:
- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

The goal of this project is to build a machine learning model that can **classify iris flowers into their correct species** based on these features.

---

## 🚀 Steps Followed
1. **Data Understanding & Exploration**
   - Checked dataset shape, info, duplicates, missing values.
   - Visualized dataset using scatterplots, histograms, pairplots, and heatmaps.
   - Key finding: **Petal length and width are the most important features**.

2. **Data Preprocessing**
   - Encoded categorical target (`Species`) into numeric labels.
   - Split dataset into training (80%) and testing (20%).
   - Standardized features for better model performance.

3. **Model Training & Evaluation**
   - Trained multiple models:
     - Logistic Regression
     - KNN
     - Decision Tree
     - Random Forest
     - Support Vector Machine (SVM)
   - Evaluated models using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

4. **Hyperparameter Tuning**
   - Used GridSearchCV to optimize parameters.
   - Found the best parameters for KNN, Decision Tree, Random Forest, and SVM.

5. **Model Insights**
   - Random Forest feature importance showed Petal Width & Petal Length as key features.
   - Decision boundary visualization (SVM) showed clear separation between Setosa and other species.
   - Versicolor and Virginica overlap slightly but SVM handled this best.

---

## 📊 Results
- **Best Model:** Support Vector Machine (RBF Kernel)  
- **Accuracy:** 100% on the test set  
- **Insights:**
  - Setosa is easiest to classify (perfect separation).
  - Versicolor & Virginica require non-linear separation.
  - Petal features are most important for classification.

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## 📂 Project Structure
