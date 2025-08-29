"# Titanic Survival Prediction" 
## Project Overview
This project predicts passenger survival on the Titanic using machine learning models. The goal is to analyze the data, preprocess it, and build predictive models to classify whether a passenger survived or not.

## Dataset
The dataset is from the [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic).  
> Note: The full dataset is not included in this repository. You can download it from Kaggle and place it in the `Data/` folder.

- `train.csv` → training data
- `test.csv` → test data


Titanic-Survival-Prediction/
│
├── Data/ # Raw datasets (ignored in GitHub)
├── Notebooks/ # Jupyter notebooks for EDA and modeling
│ ├── EDA-modelbulding-RFC.ipynb
├── .gitignore # Files/folders ignored by Git
└── README.md # Project overview


---

## Approach
1. **Exploratory Data Analysis (EDA)**  
   - Visualize survival rates by gender, class, age, etc.
   - Understand missing values and feature distributions.

2. **Data Preprocessing**  
   - Handle missing values (e.g., Age, Embarked)
   - Encode categorical variables (e.g., Sex, Embarked)
   - Scale/normalize features if required

3. **Modeling**  
   - Logistic Regression
   - Decision Tree Classifier
   - Random Forest Classifier
   - XGBoost Classifier

4. **Model Comparison**  
   - Compare models based on Accuracy, Precision, Recall, F1-score
   - Confusion matrices for better understanding

5. **Conclusion**  
   - Random Forest gave the best performance (~82% accuracy)
   - Feature importance analysis: Sex, Pclass, Fare were significant predictors

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/Aatishmaurya/Titanic-Survived-EDA-Classification-RFC.git

## Author
**Aatish Maurya**