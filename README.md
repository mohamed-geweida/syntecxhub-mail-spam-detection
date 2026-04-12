
# 📧 Spam Mail Detection using Machine Learning
<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white">
  <img src="https://img.shields.io/badge/NLP-NLTK-4CAF50?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Completed-2ECC71?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-F1C40F?style=for-the-badge">
  <img src="https://img.shields.io/badge/Internship-Syntexchub-6C63FF?style=for-the-badge&logo=briefcase&logoColor=white">
</p>


## 📌 Introduction

This project implements a **Spam Mail Detection system** using Natural Language Processing (NLP) and Machine Learning techniques. The model classifies emails as **spam** or **ham (not spam)** based on their textual content.

The workflow includes:

* Text preprocessing (cleaning, stemming, stopword removal)
* Feature extraction using Bag-of-Words
* Model training using a Random Forest classifier

---

## 📂 Table of Contents

* [Introduction](#-introduction)
* [Features](#-features)
* [Installation](#-installation)
* [Usage](#-usage)
* [Dataset](#-dataset)
* [Project Workflow](#-project-workflow)
* [Dependencies](#-dependencies)
* [Configuration](#-configuration)
* [Examples](#-examples)
* [Troubleshooting](#-troubleshooting)
* [Contributors](#-contributors)
* [License](#-license)

---

## 🚀 Features

* Email text preprocessing (lowercasing, punctuation removal)
* Stopword removal using NLTK
* Word stemming using Porter Stemmer
* Feature extraction with `CountVectorizer`
* Model training with `RandomForestClassifier`
* Model evaluation using test data

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/spam-mail-detection.git
cd spam-mail-detection
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Download NLTK stopwords:

```python
import nltk
nltk.download('stopwords')
```

---

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook spam-mail-detection.ipynb
```

Or execute the script version (if converted):

```bash
python main.py
```

---

## 📊 Dataset

The dataset used:

* **File:** `spam_ham_dataset.csv`
* **Location:** `dataset/`
* **Columns:**

  * `text`: Email content
  * `label_num`: Target (0 = ham, 1 = spam)

---

## 🔄 Project Workflow

### 1. Data Loading

```python
df = pd.read_csv('dataset/spam_ham_dataset.csv')
```

### 2. Text Preprocessing

* Remove line breaks
* Convert to lowercase
* Remove punctuation
* Remove stopwords
* Apply stemming

### 3. Feature Extraction

```python
vectorizer = CountVectorizer()
X = vectorizer.fit_transform(corpus).toarray()
```

### 4. Train-Test Split

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
```

### 5. Model Training

```python
clf = RandomForestClassifier(n_jobs=-1)
clf.fit(X_train, y_train)
```

### 6. Evaluation

```python
clf.score(X_test, y_test)
```

---

## 📦 Dependencies

* Python 3.x
* NumPy
* Pandas
* NLTK
* Scikit-learn

Install all with:

```bash
pip install numpy pandas nltk scikit-learn
```

---

## ⚙️ Configuration

You can modify:

* `test_size` in `train_test_split`
* Model parameters in `RandomForestClassifier`
* Text preprocessing steps (e.g., stemming, stopwords)

---

## 💡 Examples

Example prediction workflow (to extend project):

```python
sample = ["Congratulations! You've won a free ticket."]
sample = vectorizer.transform(sample).toarray()
prediction = clf.predict(sample)
print(prediction)
```

---

## 🛠 Troubleshooting

**Issue:** NLTK stopwords not found
**Solution:**

```python
import nltk
nltk.download('stopwords')
```

**Issue:** Dataset not found

* Ensure file path: `dataset/spam_ham_dataset.csv`

---

## 👥 Contributors

* mohamed-geweida – Initial work

---

## 📄 License

This project is licensed under the MIT License.

---

## 📌 Notes / Possible Improvements

* Use TF-IDF instead of CountVectorizer
* Try other models (Naive Bayes, SVM)
* Deploy as a web app (Flask / Streamlit)
* Add model saving/loading (pickle)

---