 📧 SMS Spam Detection using Scikit-learn

This project demonstrates a simple **spam detection model** using Python and Scikit-learn.  
It trains a **Naive Bayes classifier** on an SMS dataset to classify messages as either **ham (not spam)** or **spam**.

---

## 🚀 Features
- Loads a real-world SMS dataset (spam vs ham).
- Preprocesses text using **TF-IDF vectorization**.
- Trains a **Multinomial Naive Bayes** model.
- Evaluates performance with **accuracy score**.
- Provides a helper function `check_spam(msg)` to test custom messages.

---

## 📂 Dataset
The dataset is sourced from [Markham’s PyCon 2016 tutorial](https://github.com/justmarkham/pycon-2016-tutorial).  
It contains ~5,574 SMS messages labeled as:
- `ham` → legitimate message
- `spam` → unwanted/advertisement message
