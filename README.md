✈️ Airline Passenger Satisfaction Prediction

Machine Learning Comparative Study | B.Tech Artificial Intelligence & Data Science

"Python" (https://img.shields.io/badge/Python-3.x-blue)
"Machine Learning" (https://img.shields.io/badge/Domain-Machine%20Learning-orange)
"Google Colab" (https://img.shields.io/badge/Platform-Google%20Colab-yellow)
"Status" (https://img.shields.io/badge/Status-Completed-success)

📌 Project Overview

This project uses Machine Learning techniques to predict airline passenger satisfaction based on passenger demographics, travel information, flight details and onboard service ratings.

The objective is to compare multiple Machine Learning algorithms, evaluate their performance and identify the most effective classification model.

The project demonstrates a complete Pattern Recognition and Machine Learning workflow, from data preprocessing to model evaluation and unsupervised learning.

🎯 Project Objectives

- Analyze airline passenger satisfaction data.
- Perform data cleaning and preprocessing.
- Explore relationships between passenger characteristics and satisfaction.
- Implement and compare multiple Machine Learning algorithms.
- Evaluate models using standard performance metrics.
- Identify important features influencing passenger satisfaction.
- Apply dimensionality reduction and clustering techniques.

📊 Dataset Information

The project uses the Airline Passenger Satisfaction dataset.

Dataset| Records| Columns
Training| 103,904| 25
Testing| 25,976| 25
Total| 129,880| 25

Target variable: "satisfaction"

Two classes:

- Satisfied
- Neutral or dissatisfied

The dataset includes:

- Passenger demographics
- Customer type
- Type of travel
- Travel class
- Flight distance
- Inflight service ratings
- Departure and arrival delays
- Passenger satisfaction

The dataset files ("train.csv" and "test.csv") are loaded separately in Google Colab and are not included in this repository.

⚙️ Project Workflow

```mermaid
flowchart TD
    A["Airline Passenger Dataset"] --> B["Data Loading"]
    B --> C["Data Cleaning"]
    C --> D["Exploratory Data Analysis"]
    D --> E["Data Preprocessing"]
    E --> F["Feature Selection"]
    F --> G["Train and Validation Split"]
    G --> H["12 Machine Learning Models"]
    H --> I["Model Comparison"]
    I --> J["Best Model Selection"]
    J --> K["Final Test Evaluation"]
    K --> L["PCA and Clustering Analysis"]
    L --> M["Final Results and Conclusion"]
```

🤖 Machine Learning Algorithms Implemented

The notebook compares 12 classification configurations:

No.| Algorithm
1| Logistic Regression
2| Decision Tree – Gini
3| Decision Tree – Entropy
4| Random Forest
5| Gaussian Naive Bayes
6| Support Vector Machine (RBF)
7| K-Nearest Neighbors
8| Gradient Boosting
9| HistGradientBoosting
10| Perceptron
11| Multi-Layer Perceptron (MLP)
12| XGBoost

Additional techniques:

- Principal Component Analysis (PCA)
- K-Means Clustering
- Gaussian Mixture Model (GMM)
- DBSCAN
- Mutual Information-based Feature Selection

🏆 Model Performance

HistGradientBoosting achieved the highest validation F1-score among the evaluated classifiers and was selected for final testing.

Final Test Results

Evaluation Metric| Score
Accuracy| 96.41%
Precision| 97.52%
Recall| 94.21%
F1-Score| 95.84%
ROC-AUC| 99.52%

Best Performing Model: HistGradientBoosting Classifier

The model was refitted on the complete training dataset and evaluated on the separate test dataset.

Cross-Validation

The selected model achieved a mean F1-score of 0.9504 ± 0.0009 using 3-fold stratified cross-validation on a reproducible training subset.

🔍 Feature Analysis

Mutual Information analysis identified the following leading features:

1. Online boarding
2. Inflight wifi service
3. Class
4. Type of Travel
5. Inflight entertainment
6. Seat comfort

These features showed strong information relationships with passenger satisfaction in the analysis.

📈 Evaluation Techniques

The project uses:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report
- Cross-validation
- Silhouette Score for clustering analysis

🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

🚀 How to Run the Project

1. Open the Jupyter Notebook in this repository.
2. Click Open in Colab or download the notebook.
3. Upload the ZIP file containing "train.csv" and "test.csv" when prompted, or use the notebook's dataset download fallback.
4. Run the notebook cells sequentially.
5. Review the visualizations, model comparisons and final evaluation results.

💡 Conclusion

This project demonstrates how Machine Learning can be applied to understand and predict airline passenger satisfaction.

Among the evaluated classification models, HistGradientBoosting achieved the strongest validation performance and delivered 96.41% accuracy on the separate test dataset.

The analysis also highlights the importance of online boarding, inflight Wi-Fi, travel class and other service-related factors in predicting passenger satisfaction.

The project provides a practical example of applying Pattern Recognition and Machine Learning concepts to a real-world transportation problem.

👨‍🎓 Academic Information

Programme: B.Tech Artificial Intelligence & Data Science

Course: Pattern Recognition and Machine Learning

Project: Airline Passenger Satisfaction Prediction

Platform: Google Colab

---

⭐ If you find this project useful, consider giving this repository a star!
