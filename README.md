# Spam Email Detection using Machine Learning and Streamlit

This project is a web-based spam email classifier built using Python, Streamlit, and Scikit-learn. It allows users to input any email text and classify it as Spam or Ham  (Not Spam) using a trained Naive Bayes model.

##  Features

- Uses TfidfVectorizer for text feature extraction
- Built with Multinomial Naive Bayes classifier
- Interactive Streamlit web app
- Option to retrain the model on demand
- Saves and loads models using Joblib for speed and persistence



##  Technologies Used

- Python 3.x
- Streamlit
- Pandas
- Scikit-learn
- Joblib

##  Project Structure

├── streamlit_app.py # Main web app file
├── spam.csv # Dataset (SMS spam collection)
├── tfidf_vectorizer.joblib # Saved vectorizer (auto-generated)
├── spam_model.joblib # Saved model (auto-generated)
├── spam_classification_NaiveBayes.ipynb # Jupyter Notebook version (Naive Bayes)
├── spam_classification_LogisticReg.ipynb # Jupyter Notebook version (Logistic Regression)


