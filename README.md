📧 Email Spam Detection using Machine Learning
📌 Objective

The objective of this project is to build an Email Spam Detector using Python and Machine Learning that can automatically classify incoming emails as Spam or Non-Spam (Ham).
This helps in identifying unwanted, fraudulent, or phishing emails and improves email security.

🧠 Problem Description

Spam emails are sent in bulk and often contain advertisements, scams, or phishing links. Manually filtering such emails is inefficient.
Machine learning techniques can learn patterns from previously labeled emails and accurately classify new emails.

🛠 Tools & Technologies Used

Programming Language: Python

Libraries:

pandas – data handling

numpy – numerical operations

scikit-learn – machine learning algorithms

Machine Learning Algorithm:

Naive Bayes Classifier

Concepts Used:

Natural Language Processing (NLP)

Bag of Words (CountVectorizer)

⚙️ Steps Performed

Data Collection

Used a labeled email dataset containing spam and non-spam messages.

Data Preprocessing

Removed unnecessary columns

Converted text labels (spam/ham) into numerical values

Cleaned and prepared text data

Feature Extraction

Converted email text into numerical features using CountVectorizer

Dataset Splitting

Divided the data into training and testing sets

Model Training

Trained a Naive Bayes classifier on the training dataset

Model Testing

Evaluated the model using accuracy and classification metrics

Prediction

Tested the model with custom email inputs

📊 Outcome

The model successfully classifies emails as Spam or Not Spam

Achieved high accuracy (~95%+) on test data

The system can effectively detect spam and phishing emails
