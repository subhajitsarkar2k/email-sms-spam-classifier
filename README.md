# Email and SMS Spam Classifier

## Project Overview

The **Email and SMS Spam Classifier** is a machine learning-based application developed using Python to identify whether a text message is **Spam** or **Not Spam (Ham)**.

The project applies Natural Language Processing (NLP) and machine learning techniques to analyse text messages and classify them based on their content. It covers the complete machine learning workflow, from data preprocessing and exploratory data analysis to model training, evaluation, and deployment through an interactive web application.

## Objectives

- Build a machine learning model to distinguish spam messages from legitimate messages.
- Understand and apply text preprocessing techniques for natural language data.
- Explore and compare different classification algorithms.
- Develop an interactive interface for real-time message classification.

## Project Workflow

1. **Data Cleaning:** Prepared the dataset by handling inconsistencies and preparing the text for analysis.
2. **Exploratory Data Analysis (EDA):** Explored the dataset to understand message distribution and identify patterns.
3. **Text Preprocessing:** Applied NLP techniques to clean and transform text into a format suitable for machine learning.
4. **Model Building:** Trained and tested multiple classification algorithms.
5. **Model Evaluation:** Compared model performance to identify suitable classifiers.
6. **Model Persistence:** Saved trained models and the text vectorizer using Pickle.
7. **Deployment:** Developed an interactive web interface using Streamlit to classify user-provided messages.

## Technologies and Libraries

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Natural Language Processing:** NLTK
- **Machine Learning:** Scikit-learn
- **Model Persistence:** Pickle
- **Web Application:** Streamlit

## Machine Learning Algorithms

Several classification algorithms were explored during development. The following models demonstrated the best performance among those tested:

- Multinomial Naive Bayes
- Random Forest Classifier
- Extra Trees Classifier

## Repository Structure

| File | Description |
|---|---|
| `sms-spam-detection.ipynb` | Jupyter Notebook containing data exploration, preprocessing, model training, and evaluation. |
| `spam.csv` | Dataset used for spam classification. |
| `app.py` | Streamlit application for interactive message classification. |
| `model.pkl` | Saved machine learning model. |
| `vectorizer.pkl` | Saved text vectorizer used to transform messages into numerical features. |

## Running the Application

1. Clone the repository:

   ```bash
   git clone https://github.com/subhajitsarkar2k/email-sms-spam-classifier.git
   ```

2. Navigate to the project directory:

   ```bash
   cd email-sms-spam-classifier
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn nltk scikit-learn streamlit
   ```

4. Launch the Streamlit application:

   ```bash
   streamlit run app.py
   ```

5. Enter a message in the application to check whether it is classified as Spam or Not Spam.

## Certificates and Internship

This project was completed as part of my Machine Learning and AI learning experience at **Ardent Computech, Kolkata**. Following the completion of the project, I received internship and training certificates from the institute.

The certificate documents are available in this repository:

- `Ardent_Industrial_internship_certificate.pdf`
- `Ardent_Industrial_Training_certificate.pdf`
- `ARDENT_Internship_Program_certificate.pdf`
- `Ardent_Project_Letter.pdf`

## Learning Outcomes

Through this project, I gained practical experience in:

- Preparing and analysing textual datasets.
- Applying Natural Language Processing techniques.
- Training and evaluating machine learning classification models.
- Comparing different algorithms for a classification problem.
- Saving and reusing trained machine learning models.
- Building and deploying an interactive machine learning application.

---

**Author:** Subhajit Sarkar

**GitHub Repository:** [Email and SMS Spam Classifier](https://github.com/subhajitsarkar2k/email-sms-spam-classifier)

[Ardent_Industrial_internship_certificate.pdf](https://github.com/user-attachments/files/16562391/Ardent_Industrial_internship_certificate.pdf)

[Ardent_Industrial_Training_certificate.pdf](https://github.com/user-attachments/files/16562393/Ardent_Industrial_Training_certificate.pdf)

[ARDENT_Internship_Program_certificate.pdf](https://github.com/user-attachments/files/16562395/ARDENT_Internship_Program_certificate.pdf)

[Ardent_Project_Letter.pdf](https://github.com/user-attachments/files/16562396/Ardent_Project_Letter.pdf)
