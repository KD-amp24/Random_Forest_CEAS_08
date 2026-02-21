# Random_Forest_CEAS_08
This project builds a machine learning pipeline to classify emails in the CEAS_08 dataset as either phishing or legitimate.

Overview

This project builds a machine learning pipeline to classify emails in the CEAS_08 dataset as either phishing (1) or legitimate (0). The system follows a structured sequence of steps: loading the dataset, cleaning and preparing the text, converting text into numerical features, training a Random Forest classifier, evaluating its performance, and generating outputs for interpretation.

1. Dataset Loading

The pipeline begins by loading the CEAS_08.csv file using Python’s data handling tools. The dataset contains email content and corresponding labels indicating whether each email is phishing or legitimate.
Only the relevant columns are selected:
•	The email body (text content)
•	The label (0 for legitimate, 1 for phishing)
Any rows with missing values are removed to ensure clean input for the model.


2. Text Preprocessing

Since machine learning models cannot directly interpret raw text, the email content must first be cleaned and standardized.
The preprocessing stage performs the following:
•	Converts all text to lowercase
•	Removes website links
•	Removes email addresses
•	Removes special characters and punctuation
•	Removes extra spaces
This ensures that the model learns from meaningful language patterns rather than noise.
The cleaned text is stored in a new column and used for feature extraction.


3. Feature Extraction Using TF-IDF

Machine learning models require numerical input. To convert text into numbers, the pipeline uses Term Frequency-Inverse Document Frequency (TF-IDF).
TF-IDF works by:
•	Counting how frequently words appear in each email
•	Reducing the weight of very common words that appear in many emails
•	Highlighting more distinctive words
The vectorizer also considers:
•	Single words (unigrams)
•	Two-word combinations (bigrams)
The output of this stage is a large numerical feature matrix where:
•	Each row represents one email
•	Each column represents a word or word pair
•	Each value represents the importance of that word in that email


4. Train-Test Split

The dataset is divided into two parts:
•	80 percent for training the model
•	20 percent for testing its performance
Stratified sampling is used to preserve the original proportion of phishing and legitimate emails in both sets.


5. Model Training: Random Forest Classifier

A Random Forest classifier is trained on the training data.
Random Forest works by:
•	Building multiple decision trees
•	Allowing each tree to make a prediction
•	Combining their outputs to make a final decision
Because it uses many trees, it is robust and less prone to overfitting compared to a single decision tree.
The model learns patterns in word usage that distinguish phishing emails from legitimate ones.


6. Model Evaluation

After training, the model makes predictions on the unseen test set.
The following performance metrics are computed:
Accuracy
Measures the overall correctness of predictions.
Precision
Measures how many emails predicted as phishing are actually phishing.
Recall
Measures how many actual phishing emails were correctly detected.
F1-score
Balances precision and recall into a single measure.
A classification report is printed to summarize performance for both classes.
A report on the accuracy of the training and testing is also printed to address concerns about model overfitting.


7. Confusion Matrix

A confusion matrix is generated to show detailed prediction results:
•	True Positives: phishing emails correctly identified
•	True Negatives: legitimate emails correctly identified
•	False Positives: legitimate emails incorrectly flagged as phishing
•	False Negatives: phishing emails missed by the model
This matrix helps identify whether the system is more likely to miss phishing emails or wrongly flag legitimate ones.


8. Output Files

The pipeline produces:
•	A printed performance summary in the console
•	A classification report with detailed metrics
•	A saved confusion matrix image file
•	A saved text file containing the performance report
These outputs allow for reproducibility and documentation.


Conclusion

This pipeline takes raw email data and transforms it into a structured machine learning system capable of detecting phishing emails. It systematically moves from raw text to numerical representation, trains a robust classification model, and evaluates its effectiveness using standard performance metrics.
The approach is efficient, interpretable, and suitable for cybersecurity applications involving automated phishing detection.
