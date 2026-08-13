

## 📌 Project Information

**Project:** Movie Review Sentiment Analysis Using Bag of Words  
**Batch:** Data Science MITM  
 

---

## 🎯 Objective

The objective of this project is to build an NLP-based **Movie Review Sentiment Analysis System** that classifies movie reviews as:

- 🟢 Positive
- 🔴 Negative

The project uses the **Bag of Words (BoW)** technique to convert text into numerical features and **Multinomial Naive Bayes** for sentiment classification.

---

## 🔄 NLP Pipeline

The complete workflow of the project is:

```text
Raw Movie Reviews
        ↓
Text Preprocessing
        ↓
Cleaned Text
        ↓
Bag of Words
        ↓
Numerical Features
        ↓
Train/Test Split
        ↓
Multinomial Naive Bayes
        ↓
Prediction
        ↓
Model Evaluation

Movie-Review-Sentiment-Analysis/

📂 Dataset

The dataset contains movie reviews with the following columns:

Column	Description
review	Movie review text
sentiment	Positive or Negative

The dataset contains at least 2,000 movie reviews.

Example
Review	Sentiment
The movie was amazing and beautifully directed.	Positive
I really enjoyed the story and acting.	Positive
The movie was boring and too slow.	Negative
The acting was terrible and the story was weak.	Negative
📝 TASK 1 – Load and Understand the Dataset

The following steps were performed:

Imported required Python libraries.
Loaded the movie review dataset.
Displayed the first 10 records.
Checked the number of rows and columns.
Checked for missing values.
Checked Positive and Negative review distribution.
Checked the number of unique sentiment classes.
Dataset Information
Rows: 2000+
Columns: 2+
Classes: 2

🧹 TASK 2 – Text Preprocessing

NLP preprocessing was performed on the review column.

Preprocessing Steps
Convert text to lowercase.
Remove HTML tags.
Remove punctuation.
Remove special characters.
Remove numbers where appropriate.
Tokenize the text.
Remove stopwords.
Apply stemming or lemmatization.
Create a final cleaned-text column.
Example

Original:

"The movie was AMAZING!!! I really loved it."

After preprocessing:

movie amazing really loved

📊 TASK 3 – Explore the Text Data

Basic text analysis was performed to understand the movie reviews.

Analysis
Find the most frequently occurring words.
Display the Top 20 most frequent words.
Compare frequent words in Positive and Negative reviews.
Generate a Positive Review Word Cloud.
Generate a Negative Review Word Cloud.
Visualizations
📊 Positive vs Negative Reviews – Count Plot
📊 Top 20 Most Frequent Words
☁️ Positive Reviews Word Cloud
☁️ Negative Reviews Word Cloud
📈 Review Length Histogram

🧮 TASK 4 – Create Bag of Words

The CountVectorizer technique was used to implement the Bag of Words model.

Steps
Create CountVectorizer.
Fit the vectorizer on training reviews.
Extract the vocabulary.
Display the vocabulary.
Convert training reviews into numerical vectors.
Convert testing reviews into numerical vectors.
Display the shape of the resulting matrices.
Example
Vocabulary:
['amazing', 'acting', 'bad', 'beautiful', 'boring', ...]

X_train shape:
(1600, 5000)

X_test shape:
(400, 5000)
│
├── 📓 Movie_Review_Sentiment_Analysis.ipynb
├── 📄 README.md
├── 📊 movie_reviews.csv
│
└── 📁 images/
    ├── positive_wordcloud.png
    ├── negative_wordcloud.png
    ├── confusion_matrix.png
    └── frequent_words.png

🔢 TASK 5 – Understand the Bag of Words Vector

At least 3 reviews were selected to understand their BoW vectors.

The following were identified:

Which words are present?
How many times each word occurs?
Which vocabulary positions contain non-zero values?
Code Used
np.where(X_train_np[0] != 0)

This identifies the vocabulary positions where the selected review has non-zero word counts.

🤖 TASK 6 – Train Naive Bayes Classifier

A Multinomial Naive Bayes classifier was used.

Model Flow
CountVectorizer
      ↓
Bag of Words Matrix
      ↓
MultinomialNB
      ↓
Model Training
      ↓
Prediction

The model was trained using:

BoW training features
Training sentiment labels

The trained model was then used to predict the sentiment of test reviews.

📈 TASK 7 – Evaluate the Model

The model was evaluated using:

Accuracy
Precision
Recall
F1-score
Confusion Matrix
Classification Report
Evaluation Metrics

Accuracy

Measures the percentage of correctly classified reviews.

Precision

Measures how many predicted reviews of a particular class were actually correct.

Recall

Measures how many actual reviews of a particular class were correctly identified.

F1-score

Provides a balance between Precision and Recall.

🧪 TASK 8 – Test With New Reviews

At least 10 new movie reviews were manually created.

Each review was passed through:

New Review
    ↓
Preprocessing
    ↓
CountVectorizer
    ↓
BoW Vector
    ↓
Naive Bayes
    ↓
Prediction
Example 1
This movie was fantastic and I loved every scene.

Expected:

Positive
Example 2
The movie was extremely boring and disappointing.

Expected:

Negative

The same preprocessing and BoW vectorization pipeline was used for all new reviews.

⚙️ TASK 9 – Compare Different BoW Configurations

Three different Bag of Words configurations were implemented.

Model 1 – Default CountVectorizer
CountVectorizer()

This uses the default CountVectorizer configuration.

Model 2 – max_features
CountVectorizer(max_features=5000)

This limits the maximum vocabulary size to 5000 features.

Model 3 – min_df
CountVectorizer(min_df=2)

This removes words that appear in fewer than 2 documents.

🚀 How to Run the Project
Step 1 – Open Google Colab

Open Google Colab and create a new notebook.

Step 2 – Upload Dataset

Upload the movie review dataset.

The dataset should contain:

review
sentiment
Step 3 – Run the Notebook

Run the cells in this order:

1. Import Libraries
2. Load Dataset
3. Understand Dataset
4. Text Preprocessing
5. Text Exploration
6. Word Clouds
7. Train/Test Split
8. CountVectorizer
9. BoW Vector Analysis
10. Multinomial Naive Bayes
11. Model Evaluation
12. New Review Prediction
13. BoW Configuration Comparison

