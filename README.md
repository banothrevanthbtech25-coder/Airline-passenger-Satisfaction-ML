✈️ Airline Passenger Satisfaction Prediction

Machine Learning Comparative Study | B.Tech Artificial Intelligence & Data Science

"Python" (https://img.shields.io/badge/Python-3.x-blue)
"Machine Learning" (https://img.shields.io/badge/Domain-Machine_Learning-orange)
"Platform" (https://img.shields.io/badge/Platform-Google_Colab-yellow)
"Status" (https://img.shields.io/badge/Status-Completed-success)

📌 Project Overview

This project applies Machine Learning techniques to predict airline passenger satisfaction using passenger demographics, travel information, flight details, and onboard service ratings.

The objective is to compare multiple classification algorithms, evaluate their performance, and identify the best-performing model.

🎯 Project Objectives

- Analyze airline passenger satisfaction data.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Implement and compare classification algorithms.
- Evaluate model performance using standard metrics.
- Identify important features influencing satisfaction.
- Apply dimensionality reduction and clustering techniques.

📊 Dataset Information

The project uses the Airline Passenger Satisfaction dataset.

Dataset| Records| Columns
Training| 103,904| 25
Testing| 25,976| 25
Total| 129,880| 25

Target variable: "satisfaction"

Classes:

- Satisfied
- Neutral or dissatisfied

The dataset contains passenger demographics, customer type, travel class, flight distance, service ratings, and flight delays.

Dataset files are not included in this repository. Refer to the notebook for dataset loading instructions.

##⚙️ Project Workflow

```mermaid
```
flowchart TD
A[Dataset] --> B[Data Cleaning]
B --> C[Exploratory Data Analysis]
C --> D[Preprocessing]
D --> E[Feature Selection]
E --> F[Train and Validation Split]
F --> G[Model Training]
G --> H[Model Comparison]
H --> I[Best Model Selection]
I --> J[Final Test Evaluation]
J --> K[PCA and Clustering]
K --> L[Conclusion]
```

##🤖 Machine Learning Algorithms

The notebook evaluates 12 classification configurations:

1. Logistic Regression
2. Decision Tree - Gini
3. Decision Tree - Entropy
4. Random Forest
5. Gaussian Naive Bayes
6. Support Vector Machine (RBF)
7. K-Nearest Neighbors
8. Gradient Boosting
9. HistGradientBoosting
10. Perceptron
11. Multi-Layer Perceptron
12. XGBoost

Additional Techniques

- Principal Component Analysis (PCA)
- K-Means Clustering
- Gaussian Mixture Model (GMM)
- DBSCAN
- Mutual Information Feature Selection

🏆 Model Performance

Best-performing model: HistGradientBoosting Classifier

Evaluation Metric| Test Score
Accuracy| 96.41%
Precision| 97.52%
Recall| 94.21%
F1-Score| 95.84%
ROC-AUC| 99.52%

The selected model achieved a mean F1-score of 0.9504 ± 0.0009 using 3-fold stratified cross-validation on a reproducible training subset.

🔍 Feature Analysis

The leading features identified through Mutual Information analysis include:

1. Online boarding
2. Inflight Wi-Fi service
3. Class
4. Type of Travel
5. Inflight entertainment
6. Seat comfort

📈 Evaluation Techniques

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Classification Report
- Cross-validation
- Silhouette Score

🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

🚀 How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter.
3. Upload the required "train.csv" and "test.csv" dataset files as instructed in the notebook.
4. Install the dependencies listed in "requirements.txt".
5. Execute the notebook cells sequentially.
6. Explore the visualizations, model comparisons, and final evaluation results.

💡 Conclusion

This project demonstrates the application of Machine Learning in predicting airline passenger satisfaction.

Among the evaluated classification models, HistGradientBoosting achieved the strongest validation performance and delivered 96.41% accuracy on the separate test dataset.

The analysis also highlights the importance of online boarding, inflight Wi-Fi, travel class, and other service-related factors in understanding passenger satisfaction.

🎓 Academic Information

- Programme: B.Tech Artificial Intelligence & Data Science
- Course: Pattern Recognition and Machine Learning
- Project: Airline Passenger Satisfaction Prediction
- Platform: Google Colab

---
