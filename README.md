# Sentiment-Analysis

An end-to-end Deep Learning web application that classifies text sentiment (Positive / Negative) using a Long Short-Term Memory (LSTM) neural network.

This project demonstrates the complete Machine Learning lifecycle — from data preprocessing and model training to deployment via a Flask web interface.

## 📌 Project Overview

This application performs real-time sentiment classification on user-provided text input.

It showcases:

- Natural Language Processing (NLP)
- Deep Learning using LSTM
- Model serialization and loading
- Backend integration using Flask
- End-to-end ML deployment workflow

The system processes raw text, converts it into numerical sequences, feeds it into a trained LSTM model, and returns sentiment predictions through a web interface.

---

## 🧠 Model Architecture

The deep learning model consists of:

- **Embedding Layer** – Converts words into dense vectors  
- **LSTM Layer** – Captures sequential dependencies in text  
- **Dense Output Layer (Sigmoid Activation)** – Binary sentiment classification  

### 🔄 Text Preprocessing Pipeline

- Lowercasing
- Removing special characters
- Stopword removal
- Stemming
- Tokenization
- Sequence padding

Saved model artifacts:
- `lstm_model.h5` → Trained LSTM model  
- `tokenizer.pkl` → Fitted tokenizer object  

---

## 🏗 System Workflow

```
User Input (Web UI)
        ↓
Flask Backend
        ↓
Text Cleaning & Preprocessing
        ↓
Tokenizer → Sequence Padding
        ↓
LSTM Model Prediction
        ↓
Sentiment Output (Positive / Negative)
```

---

## 🗂 Project Structure

```
Sentiment-Analysis/
│
├── main.py                      # Flask app & prediction logic
├── sentiment-analysis.ipynb     # Model training notebook
├── lstm_model.h5                # Saved trained model
├── tokenizer.pkl                # Saved tokenizer
├── templates/
│   └── index.html               # Web interface
└── README.md
```

---

## ⚙️ Tech Stack

**Programming Language**
- Python

**Machine Learning**
- TensorFlow
- Keras
- LSTM (Recurrent Neural Networks)

**Natural Language Processing**
- NLTK
- Tokenization & Padding

**Backend**
- Flask

**Frontend**
- HTML (Jinja Templates)

---

## 📊 Example Prediction

**Input:**  
"The movie was absolutely fantastic and inspiring!"

**Output:**  
Sentiment: Positive  
Confidence Score: 0.91  

---

## ▶️ How to Run Locally

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/surisettyrahul/Sentiment-Analysis.git
cd Sentiment-Analysis
```

### 2️⃣ Install Dependencies

```bash
pip install flask tensorflow keras nltk numpy pandas matplotlib scikit-learn
```

### 3️⃣ Run the Application

```bash
python main.py
```

Open your browser and navigate to:

```
http://127.0.0.1:5000/
```

Enter text and receive real-time sentiment predictions.

---

## 💡 Key Highlights

- Built an end-to-end NLP pipeline
- Implemented sequence modeling using LSTM
- Integrated trained ML model into a web application
- Demonstrated real-time inference capability
- Applied production-oriented ML workflow





---

## 📄 License

This project is developed for educational and portfolio purposes.
