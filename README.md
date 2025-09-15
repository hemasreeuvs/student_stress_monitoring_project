# student_stress_monitoring_project

This project focuses on analyzing student stress data and building a machine learning model to predict stress levels based on various factors. The end-to-end workflow covers data preprocessing, model training, and performance evaluation.

--

# Key Objective
The main objective of this project was to perform a multiclass classification to predict a student's stress level (Distress, Eustress, or No Stress) based on survey responses.

--

# Methodology & Workflow

The following steps were performed to prepare the data and train the model:

1.  **Data Preprocessing**: The dataset was loaded, and columns were renamed for clarity. The target variable's long descriptive values were cleaned and simplified into distinct categories.

2. **Data Splitting**: The dataset was divided into features (X) and a target variable (y). It was then split into an 80% training set and a 20% testing set to ensure proper model evaluation.

# Feature & Target Preparation:

**Feature Scaling**: All numerical features were scaled using StandardScaler to standardize the data.

**Label Encoding**: The categorical target variable was encoded into numerical values (0, 1, 2) using LabelEncoder.

**Model Training**: A Logistic Regression model was trained on the prepared training data.

**Model Evaluation**: The trained model's performance was evaluated on the unseen test data using a classification report and a confusion matrix to assess accuracy, precision, and recall.

--
# Interpretation of the Report
Classes 0, 1, and 2: These numbers represent the three stress categories. Based on your previous analysis showing that over 91% of students had Eustress, we can infer that:

Class 1 is Eustress (with 156 samples).

Classes 0 and 2 are Distress and No Stress (with 6 and 7 samples respectively). This shows your test data is highly imbalanced, with Eustress being the dominant category.

# Precision:

The model has a perfect precision of 1.00 for class 0 (Distress) and class 2 (No Stress). This means that every time the model predicted a student was in these categories, it was 100% correct.

# Recall:

The model has perfect recall of 1.00 for class 1 (Eustress), which means it correctly identified all of the Eustress cases.

However, the recall is lower for class 0 (0.83) and class 2 (0.71). This means the model failed to identify all of the actual students in these categories. For example, it only correctly identified 83% of the actual Distress cases.

# F1-Score:

The F1-score is very high for the dominant class (0.99 for Eustress) because both precision and recall are high.

The lower F1-scores for classes 0 (0.91) and 2 (0.83) reflect the imbalance between their precision and recall.

Based on the data you provided, here is the completed conclusion section for your README file.

# Conclusion & Results

The analysis of the raw data provided the following insights into student stress levels:

An overwhelming **91.1%** of students reported "Eustress," indicating they experience a positive or motivating form of stress.

**5.1%** of students reported "No Stress."

Only **3.8%** of students reported "Distress," or negative stress.
