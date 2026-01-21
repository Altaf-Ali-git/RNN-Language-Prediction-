

# 🌍 Language Detection using RNN (Deep Learning)

This project is a **Language Detection System** built using a **Recurrent Neural Network (RNN)** model.
The model is trained on a multilingual language dataset and is capable of predicting the language of a given text input.
The project also includes a **Streamlit web app** for visualization and easy deployment.

---

## 📌 Project Overview

Language identification is a fundamental task in Natural Language Processing (NLP).
This project uses a deep learning-based RNN model to classify input text into its respective language.

The project consists of three major parts:

1. **Model Training**
2. **Model Prediction**
3. **Streamlit-based Web Application for Deployment**

---

## 📂 Project Structure

```
LANGUAGE-DETECTION-RNN/
│
├── saved_model/
│   ├── dataset/
│   │   └── Language Detection.csv
│   │
│   ├── simple_rnn_model.h5
│   └── tokenizer.pkl
│
├── app.py
├── eda.ipynb
├── prediction.ipynb
├── requirements.txt
├── readme.md
└── .gitignore

```

---

## ⚙️ Model Training

* Text data is cleaned and preprocessed
* Tokenization and padding applied
* RNN-based deep learning model built using TensorFlow/Keras
* Model trained on multilingual text data
* Trained model saved as `simple_rnn_model.h5`
* Tokenizer saved as `tokenizer.pkl`

---

## 🔍 Model Prediction

The trained model can predict the language of a given input text by:

* Preprocessing the input text
* Tokenizing and padding it
* Passing it to the trained RNN model
* Returning the predicted language label

---

## 🌐 Streamlit Web App

A user-friendly web interface built using **Streamlit** allows users to:

* Enter text
* Click on Predict
* Instantly see the detected language

To run the app:

```bash
streamlit run app.py
```

---

## 🧰 Tech Stack

* **Programming Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Model Type:** Recurrent Neural Network (RNN)
* **NLP Tools:** Tokenizer, Padding
* **Web Framework:** Streamlit
* **Data Handling:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Model Persistence:** Pickle, H5
* **IDE:** VS Code / Jupyter Notebook

---

## 📦 Installation

Clone the repository and install dependencies:

```bash
git clone <your-repository-link>
cd <your-project-folder>
pip install -r requirements.txt
```



## 🚀 How to Use

1. Run EDA and training notebooks
2. Save the trained model and tokenizer
3. Launch Streamlit app
4. Enter text and get detected language



## 👤 Author

Name: Altaf Ali

Role: Data Science / Machine Learning Enthusiast

Email: altafali086789@gmail.com

GitHub: https://github.com/Altaf-Ali-git

LinkedIn: https://www.linkedin.com/in/altaf-ali-9964b2308/

📜 License

This project is licensed under the MIT License. Feel free to use and modify it.

