YouTube Comment Classification & Auto-Reply System
📖 Overview

This project is an AI-based YouTube Comment Classification System that analyzes user comments and automatically categorizes them into predefined classes such as Hate/Abuse, Irrelevant/Spam, or Constructive Feedback.
Additionally, it suggests appropriate replies for each comment type, helping creators manage engagement effectively.

🧩 Project Workflow
1️⃣ Dataset Preparation

The dataset used: YoutubeCommentsDataSet.csv

The dataset contains YouTube comments labeled into various categories.

Example structure:

Comment	Category
this is trash, stop making these	Hate/Abuse
thank you	Irrelevant/Spam
the sound quality could be better but visuals were good	Constructive Feedback
2️⃣ Data Preprocessing

Loaded and cleaned text data.

Steps included:

Lowercasing comments

Removing punctuation, links, and extra spaces

Tokenizing and vectorizing text

Used CountVectorizer (from sklearn) to convert text into numerical features for model input.

3️⃣ Model Training

Machine Learning Model: Multinomial Naive Bayes

Libraries used:

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.metrics import classification_report, accuracy_score


Split dataset into train (80%) and test (20%) sets.

Trained model using the comment text and its labeled category.

4️⃣ Model Evaluation

Evaluated model on test data.

Metrics used:

Accuracy

Precision

Recall

F1-score

Printed classification report to assess performance for each class.

5️⃣ Prediction & Suggestion System

After training, the model predicts the category of any new comment.

Based on predicted category, a context-aware reply is suggested.

Example output:

💬 Comment: thank you  
📘 Category: Irrelevant/Spam  
🪄 Suggested Reply: Your comment seems off-topic. Please stay relevant 🙂  

💬 Comment: this is trash, stop making these  
📘 Category: Hate/Abuse  
🪄 Suggested Reply: We value respectful feedback. Please keep comments constructive 🙏  

6️⃣ Interactive Testing

The system allows you to enter your own comments for live classification:

Enter a comment to analyze: thank you
📘 Predicted Category: Irrelevant/Spam
💬 Suggested Reply: Your comment seems off-topic. Please stay relevant 🙂

⚙️ Tools & Libraries Used

Python 3.x

pandas

scikit-learn

numpy

matplotlib (for visualization)
