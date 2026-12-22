# Intelligent Network Intrusion Detection System Using Random Forest Machine Learning

## 1. Project Overview

The **Intelligent Network Intrusion Detection System (NIDS)** is a machine learning-based cybersecurity project designed to analyse network traffic and identify potentially malicious activities.

The system uses the **Random Forest Classifier** to examine network traffic records and classify them into two categories:

- **BENIGN (0):** Normal network traffic.
- **ATTACK (1):** Malicious or suspicious network traffic.

The project uses network traffic datasets from CICIDS2017 in CSV format. The datasets contain network-flow information and labelled traffic records.

The main objective is to build a machine learning model that can automatically distinguish normal network behaviour from potential network attacks.

## 2. Project Objectives

- Analyse network traffic datasets.
- Identify normal and malicious network traffic.
- Preprocess and clean network traffic data.
- Convert categorical attack labels into binary classes.
- Train a Random Forest machine learning model.
- Predict whether network traffic is BENIGN or ATTACK.
- Evaluate the model using machine learning performance metrics.
- Identify the most important network traffic features.
- Visualise the model's performance using graphs and a confusion matrix.
- Support cybersecurity analysis through automated intrusion detection.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Dataset loading and manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and evaluation |
| Random Forest | Classification algorithm |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Joblib | Model saving and loading |
| Google Colab / Jupyter Notebook | Development environment |
| Power BI | Optional dashboard and reporting |

## 4. Dataset Description

The project uses network traffic datasets in CSV format.

### Datasets used for the current training script

1. Monday-WorkingHours.pcap_ISCX.csv
2. Tuesday-WorkingHours.pcap_ISCX.csv
3. Wednesday-workingHours.pcap_ISCX.csv
4. Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv

These datasets contain network-flow records representing normal traffic and different types of network attacks.

### Dataset features

The CSV files contain network traffic attributes such as:

- Flow Duration
- Total Fwd Packets
- Total Backward Packets
- Flow Bytes/s
- Flow Packets/s
- Flow IAT Mean
- Flow IAT Std
- Packet Length Mean
- Packet Length Maximum
- Packet Length Minimum
- SYN Flag Count
- ACK Flag Count
- Destination Port
- Protocol

The exact available columns may vary between the dataset files.

### Target column

The original dataset contains a column named `Label`.

The project converts the original labels into two categories:

| Original label | Target value |
|---|---:|
| BENIGN | 0 |
| Any non-BENIGN label | 1 |

This means that the model identifies whether traffic is normal or an attack. It does not identify the exact attack subtype in its current binary-classification configuration.

## 5. System Architecture

The project follows these main stages:

```text
       CICIDS2017 DATASETS
                |
                v
        DATASET LOADING
                |
                v
        DATA PREPROCESSING
                |
                v
       LABEL CONVERSION
                |
                v
       FEATURE SELECTION
                |
                v
       DATASET COMBINATION
                |
                v
       TRAIN-TEST SPLITTING
                |
                v
       MISSING VALUE HANDLING
                |
                v
       RANDOM FOREST TRAINING
                |
                v
           PREDICTION
                |
                v
        MODEL EVALUATION
                |
                v
       CONFUSION MATRIX
                |
                v
        FEATURE IMPORTANCE
```

## 6. Methodology

### Step 1: Dataset Loading

The four CSV datasets are loaded using the Pandas library.

The system reads the network traffic records and checks whether the required `Label` column is available.

### Step 2: Data Cleaning

The following preprocessing operations are performed:

- Remove unnecessary spaces from column names.
- Clean the original labels.
- Remove records with missing labels.
- Convert feature values into numerical format.
- Replace infinite values with missing values.
- Remove columns containing no numerical data.

### Step 3: Label Encoding

The original labels are converted into binary classification values.

```python
df["Target"] = (
    df["Label"].str.upper() != "BENIGN"
).astype(int)
```

The output is:

- 0 represents BENIGN traffic.
- 1 represents ATTACK traffic.

### Step 4: Feature Selection

The original `Label` and newly created `Target` columns are separated from the input features.

Only numerical network traffic features are used for training.

### Step 5: Dataset Sampling

To reduce memory consumption and improve processing speed, the current script uses a maximum sample of 125,000 records per dataset.

Stratified sampling is used when both classes are present so that the class distribution is represented in the sample.

### Step 6: Combining Datasets

The processed records from the selected datasets are combined into a single dataset.

Duplicate records are removed to reduce repeated entries.

### Step 7: Training and Testing Split

The dataset is divided into two parts:

- 80% – Training dataset.
- 20% – Testing dataset.

The `train_test_split()` function is used with stratification to preserve the binary class distribution.

### Step 8: Missing Value Handling

The `SimpleImputer` method with median strategy is used to handle missing numerical values.

The imputer is fitted using the training dataset and then applied to the testing dataset.

### Step 9: Random Forest Model Training

The Random Forest Classifier is used to train the intrusion detection model.

The current model configuration is:

```python
RandomForestClassifier(
    n_estimators=100,
    max_depth=25,
    min_samples_leaf=2,
    class_weight="balanced_subsample",
    random_state=42,
    n_jobs=-1
)
```

Random Forest combines multiple decision trees to produce a classification result.

### Step 10: Prediction

After training, the model predicts the class of the testing records.

The output is either:

- BENIGN
- ATTACK

### Step 11: Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report
- Confusion matrix

### Step 12: Feature Importance

Feature importance is calculated to identify which network traffic attributes contribute most to the model's predictions.

The top 10 important features are displayed and visualised.

## 7. Machine Learning Algorithm

### Random Forest Classifier

Random Forest is a supervised machine learning algorithm used for classification and regression tasks.

It creates multiple decision trees and combines their predictions to produce the final result.

In this project, Random Forest is used to classify network traffic as BENIGN or ATTACK.

**Advantages:**

- Handles numerical network traffic data.
- Can model complex relationships between features.
- Combines multiple decision trees.
- Provides feature importance values.
- Supports class-weight adjustment.
- Can be used for binary classification.

## 8. Performance Evaluation Metrics

### Accuracy

Measures the percentage of correctly classified records.

### Precision

Measures how many records predicted as attacks are actually attacks.

### Recall

Measures how many actual attack records are correctly detected.

### F1-score

Provides a balance between precision and recall.

### Confusion Matrix

The confusion matrix shows the relationship between actual and predicted classifications.

| | Predicted BENIGN | Predicted ATTACK |
|---|---|---|
| Actual BENIGN | True Negative | False Positive |
| Actual ATTACK | False Negative | True Positive |

These metrics help evaluate the model's ability to detect network attacks.

## 9. Project Folder Structure

Organise the project files as follows:

```text
Intelligent-Network-Intrusion-Detection-System/
│
├── Dataset/
│   ├── Monday-WorkingHours.pcap_ISCX.csv
│   ├── Tuesday-WorkingHours.pcap_ISCX.csv
│   ├── Wednesday-workingHours.pcap_ISCX.csv
│   └── Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv
│
├── intrusiondetectionsystem.py
│
├── README.md
│
├── requirements.txt
│
├── confusion_matrix.png
│
├── feature_importance.png
│
└── model/
    └── network_intrusion_random_forest.joblib
```

The image and model filenames above are suggested organisation names. Keep the actual output filenames used by your Python script.

## 10. Installation and Requirements

### Prerequisites

Install the following before running the project:

- Python 3.9 or later
- Jupyter Notebook or Google Colab
- Required Python libraries
- CICIDS2017 CSV datasets

### Install required libraries

Run this command in the terminal or notebook:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib
```

### requirements.txt

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
joblib
```

## 11. How to Run the Project

### Option 1: Using Google Colab

1. Open Google Colab.
2. Create a new notebook.
3. Upload the Python project code.
4. Upload the four required CSV datasets.
5. Make sure the dataset paths in the code match the uploaded file locations.
6. Install the required libraries.
7. Run the Python code.
8. Wait for the model training process to complete.
9. View the evaluation results and visualisations.

### Option 2: Using Jupyter Notebook or Local Python

1. Download or clone the project.
2. Place the CSV files in the dataset folder.
3. Install the required Python libraries.
4. Check and update the dataset paths in the Python code.
5. Run the Python script:

```bash
python intrusiondetectionsystem.py
```

6. View the model performance and generated visualisations.

**Important:** The current script contains `/content/` dataset paths. These are Google Colab-style paths. If you run it locally, update the paths to match your computer's dataset folder.

## 12. Expected Output

After executing the project, the system displays:

- Dataset loading information.
- Number of records processed.
- Original attack label distribution.
- Number of duplicate records removed.
- Training and testing record counts.
- Model training completion message.
- Accuracy.
- Precision.
- Recall.
- F1-score.
- Classification report.
- Confusion matrix.
- Top 10 important network traffic features.

The model's actual performance values depend on the datasets, preprocessing, sampling, and train-test split.

## 13. Applications

This project can be used as an academic prototype for:

- Network traffic monitoring.
- Cybersecurity research.
- Intrusion detection.
- Identification of suspicious network traffic.
- Machine learning-based security analysis.
- Network security data visualisation.
- Understanding network attack patterns.

## 14. Advantages

- Automates the classification of network traffic.
- Uses a supervised machine learning approach.
- Processes multiple network traffic datasets.
- Identifies normal and potentially malicious traffic.
- Provides useful model evaluation metrics.
- Displays important network traffic features.
- Can be extended with additional machine learning algorithms.

## 15. Limitations

- The current model performs binary classification only.
- It does not identify the exact attack category.
- The model is trained using selected CICIDS2017 datasets.
- Sampling may exclude some rare attack records.
- A random train-test split may produce optimistic results when similar network flows occur in both sets.
- Performance on completely new network traffic is not guaranteed.
- The system is an academic prototype and should not be used as the sole protection mechanism for a live network.

For stronger evaluation, test the trained model on a separate day or network capture that was not used during training.

## 16. Future Enhancements

The project can be improved by adding:

1. **Multi-class classification:** Identify individual attack categories instead of only BENIGN and ATTACK.
2. **Additional ML algorithms:** Compare Random Forest with Decision Tree, Logistic Regression, and XGBoost.
3. **Real-time monitoring:** Analyse incoming network traffic continuously.
4. **Advanced dashboard:** Display network traffic statistics, attack predictions, and model performance.
5. **Alert system:** Generate notifications when suspicious traffic is detected.
6. **Improved evaluation:** Test the model using a separate dataset or capture.
7. **Feature optimisation:** Identify and select the most useful network traffic features.

## 17. Conclusion

The Intelligent Network Intrusion Detection System demonstrates how machine learning can be applied to network security.

By using CICIDS2017 network traffic datasets and the Random Forest Classifier, the system learns to distinguish between normal and malicious network traffic.

The project includes dataset preprocessing, feature handling, model training, prediction, performance evaluation, and feature importance analysis.

It provides a foundation for developing more advanced intrusion detection systems using machine learning.

## 18. Project Information

**Project Title:** Intelligent Network Intrusion Detection System Using Random Forest Machine Learning

**Domain:** Cybersecurity and Machine Learning

**Programming Language:** Python

**Machine Learning Algorithm:** Random Forest Classifier

**Learning Type:** Supervised Learning

**Classification Type:** Binary Classification

**Dataset:** CICIDS2017 Network Traffic Dataset

**Target Classes:** BENIGN and ATTACK

**Development Environment:** Google Colab / Jupyter Notebook

---

