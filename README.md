# 🍷 Wine Classification using Machine Learning

## 📌 Project Overview
This project uses Machine Learning algorithms to classify wine into different categories based on its chemical properties.

The project uses the built-in Wine dataset from Scikit-learn and compares two classification algorithms.

## 🎯 Objectives
- Understand and explore a real-world dataset.
- Perform data analysis and visualization.
- Build Machine Learning classification models.
- Evaluate and compare model performance.

## 📊 Dataset
- **Dataset:** Scikit-learn Wine Dataset
- **Number of samples:** 178
- **Number of features:** 13
- **Number of classes:** 3

The dataset contains chemical measurements of wine samples.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## 🤖 Machine Learning Algorithms
1. Logistic Regression
2. Random Forest Classifier

## 📈 Model Performance

### Test Set Accuracy

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 97.22% |
| Random Forest | 100% |

### 5-Fold Cross-Validation

| Algorithm | Average Accuracy |
|---|---:|
| Logistic Regression | 98.33% |
| Random Forest | 97.75% |

**Note:** Test accuracy and cross-validation accuracy are different evaluation measures. The 100% Random Forest test accuracy applies only to the selected test split and does not guarantee perfect predictions on new data.

## 📉 Data Visualization
The project includes:
- Wine class distribution.
- Feature correlation heatmap.
- Model accuracy comparison.
- Confusion matrix.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook.
4. Run the cells from top to bottom.

You can also run the notebook using Google Colab.

## 📓 Google Colab Notebook
[Open Project in Google Colab](https://colab.research.google.com/drive/1JPjob8OKtEnkaqrpvxsC2DDem3Ctkj7x?usp=sharing)

## 📁 Project Structure

```text
wine-classification-ml/
│
├── README.md
├── requirements.txt
├── wine-classification management.ipynb
│
└── screenshots/
    ├── class_distribution.png
    ├── correlation_heatmap.png
    ├── model_comparison.png
    └── confusion_matrix.png
```

## 👩‍💻 Author
**Ashwitha**

B.Tech – Computer Science and Data Science

## 🏁 Conclusion
This project demonstrates how Machine Learning algorithms can be used for wine classification. Logistic Regression and Random Forest were trained and evaluated, and their performances were compared using test accuracy and cross-validation.
