# **🛡️ 𝙎̲𝙥̲𝙖̲𝙢̲𝙂̲𝙪̲𝙖̲𝙧̲𝙙̲ : 𝙎̲𝙢̲𝙖̲𝙧̲𝙩̲. 𝙍̲𝙚̲𝙡̲𝙞̲𝙖̲𝙗̲𝙡̲𝙚̲. 𝘼̲𝙄̲-𝙋̲𝙤̲𝙬̲𝙚̲𝙧̲𝙚̲𝙙̲ 𝙎̲𝙥̲𝙖̲𝙢̲ 𝘿̲𝙚̲𝙩̲𝙚̲𝙘̲𝙩̲𝙞̲𝙤̲𝙣̲.**:->

**SpamGuard** is a lightweight web application designed to detect spam messages and potential SMS scams using a hybrid approach that combines machine learning with rule-based detection.

It uses a pre-trained NLP model with TF-IDF vectorization to analyze message content and identify suspicious patterns. Built with a **FastAPI backend** and a clean, interactive browser interface, SpamGuard provides a simple way to analyze messages and detect potential threats.

---

## ✨ 𝙵̲𝚎̲𝚊̲𝚝̲𝚞̲𝚛̲𝚎̲𝚜̲ :

- 🤖 **Machine-Learning Detection** — Uses a saved NLP classification model to estimate whether a message is spam.
- 🧠 **Hybrid Detection Engine** — Combines ML probability with keyword and regex-based scam rules.
- 🔗 **URL Detection** — Flags messages containing suspicious web links.
- 🔐 **OTP & Account Scam Detection** — Detects patterns around OTPs, verification, blocked accounts, banking and similar scams.
- 💰 **Money & Prize Detection** — Recognizes money-related, lottery, reward and promotional scam patterns.
- 🎲 **Betting Scam Detection** — Includes rules for betting, jackpot and withdrawal-related messages.
- 📊 **Confidence Score** — Returns a percentage-style confidence value with the prediction.
- 📝 **Detection Reasons** — Explains why a message was considered suspicious.
- 🕘 **Local History** — Stores recent checks in the browser using `localStorage`.
- ⚡ **FastAPI Backend** — Simple REST API with both GET and POST prediction support.
- 🎨 **Responsive UI** — Clean, modern interface built using plain HTML, CSS and JavaScript.

---

## 🏗️ 𝙰̲𝚛̲𝚌̲𝚑̲𝚒̲𝚝̲𝚎̲𝚌̲𝚝̲𝚞̲𝚛̲𝚎̲ :

```text
                    ┌─────────────────────────┐
                    │       spam.html          │
                    │   HTML + CSS + JS UI     │
                    └────────────┬────────────┘
                                 │
                                 │ /predict
                                 ▼
                    ┌─────────────────────────┐
                    │         api.py           │
                    │       FastAPI API        │
                    └────────────┬────────────┘
                                 │
                  ┌──────────────┴──────────────┐
                  │                             │
                  ▼                             ▼
       ┌────────────────────┐       ┌────────────────────┐
       │  vectorizer.pkl    │       │  spam_model.pkl    │
       │     TF-IDF         │       │  Trained ML Model  │
       └────────────────────┘       └────────────────────┘
                  │                             │
                  └──────────────┬──────────────┘
                                 ▼
                    ┌─────────────────────────┐
                    │   Rule-Based Engine     │
                    │ Keywords + Regex Rules  │
                    └────────────┬────────────┘
                                 ▼
                    ┌─────────────────────────┐
                    │ Spam / Not Spam Result  │
                    │ Confidence + Reasons    │
                    └─────────────────────────┘
```

---

## 🧰 𝚃̲𝚎̲𝚌̲𝚑̲ 𝚂̲𝚝̲𝚊̲𝚌̲𝚔̲ :

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| NLP | NLTK, Porter Stemmer, Stopwords |
| Feature Extraction | Scikit-learn TF-IDF |
| ML | Scikit-learn classifier |
| Model Storage | Joblib (`.pkl`) |
| Dataset | UCI SMS Spam Collection |
| Browser Storage | `localStorage` |

---

## 📁 𝙿̲𝚛̲𝚘̲𝚓̲𝚎̲𝚌̲𝚝̲ 𝚂̲𝚝̲𝚛̲𝚞̲𝚌̲𝚝̲𝚞̲𝚛̲𝚎̲ :

```text
SpamGuard/
│
├── api.py                  # FastAPI backend and hybrid detection logic
├── spam.html               # Frontend application
├── trainmodel.py           # Model training pipeline
├── spam.py                 # Alternative training/testing script
│
├── spam_model.pkl         # Trained ML model
├── vectorizer.pkl         # Saved TF-IDF vectorizer
│
├── dataset/
│   └── spam.csv            # Training dataset
│
├── .gitignore
└── README.md
```

> `venv/`, Python cache files and compiled Python files are intentionally excluded from Git through `.gitignore`.

---
## 🚀 𝙶̲𝚎̲𝚝̲𝚝̲𝚒̲𝚗̲𝚐̲ 𝚂̲𝚝̲𝚊̲𝚛̲𝚝̲𝚎̲𝚍̲ :

### 1. Clone the repository

```bash
git clone https://github.com/aditya6671/SpamGuard.git
cd SpamGuard
```

### 2. Create a virtual environment

#### Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install fastapi uvicorn pandas nltk joblib scikit-learn
```

### 4. Download NLTK stopwords

```bash
python -c "import nltk; nltk.download('stopwords')"
```

### 5. Start the FastAPI server

```bash
python -m uvicorn api:app --reload
```

The API will run at:

```text
http://127.0.0.1:8000
```

---

## 🌐 𝚁̲𝚞̲𝚗̲ 𝚝̲𝚑̲𝚎̲ 𝙵̲𝚛̲𝚘̲𝚗̲𝚝̲𝚎̲𝚗̲𝚍̲ :

Open `spam.html` using **VS Code Live Server**.

Typical URL:

```text
http://127.0.0.1:5500/spam.html
```

Keep the FastAPI terminal running while using the frontend.

---

## ✅ Test the Backend

### Health check

Open:

```text
http://127.0.0.1:8000/health
```

Expected response:

```json
{
  "status": "ok"
}
```

### Prediction request

Example:

```text
http://127.0.0.1:8000/predict?text=Congratulations%20you%20won%20a%20free%20prize
```

The API returns fields such as:

```json
{
  "prediction": "Spam",
  "result": "spam",
  "confidence": 95,
  "score": 0.95,
  "reasons": [
    "Suspicious keywords"
  ]
}
```

---

## 🔌 API Endpoints

### `GET /health`

Checks whether the API is running.

### `GET /predict?text=...`

Predicts whether the supplied message is spam.

### `POST /predict`

Accepts a JSON body:

```json
{
  "text": "Your message here"
}
```

---

## 🧠 𝙷̲𝚘̲𝚠̲ 𝙳̲𝚎̲𝚝̲𝚎̲𝚌̲𝚝̲𝚒̲𝚘̲𝚗̲ 𝚆̲𝚘̲𝚛̲𝚔̲𝚜̲ :

SpamGuard uses a two-part decision system:

### 1. Machine Learning

The message is cleaned using lowercase conversion, punctuation removal, stopword filtering and stemming. The resulting text is transformed with the saved TF-IDF vectorizer and passed to the saved classifier.

### 2. Rule-Based Scam Analysis

The backend checks for signals such as:

- Suspicious keywords
- URLs
- Money amounts
- Phone numbers
- OTP / verification language
- Urgent language
- Prize and lottery claims
- Betting and jackpot terms
- Withdrawal requests

The final spam score blends the ML probability with the rule-based score.

---

## 🏋️ 𝚃̲𝚛̲𝚊̲𝚒̲𝚗̲ 𝚝̲𝚑̲𝚎̲ 𝙼̲𝚘̲𝚍̲𝚎̲𝚕̲ 𝙰̲𝚐̲𝚊̲𝚒̲𝚗̲ :

The included training pipeline reads the SMS dataset from:

```text
dataset/spam.csv
```

Then it:

1. Loads the dataset
2. Cleans the text
3. Creates TF-IDF features
4. Splits the data into training and testing sets
5. Trains a classifier
6. Prints evaluation metrics
7. Saves `spam_model.pkl`
8. Saves `vectorizer.pkl`

Run:

```bash
python trainmodel.py
```

> The repository also contains `spam.py`, which provides an alternative training/testing implementation.

---
## 📊 𝙳̲𝚊̲𝚝̲𝚊̲𝚜̲𝚎̲𝚝̲ :

The project uses the **UCI SMS Spam Collection** dataset. The frontend project description identifies it as a collection of **5,572 SMS messages** and displays an approximately **98% accuracy** figure. The training script calculates the actual accuracy and classification report each time the model is trained.

---

## 🛡️ 𝙴̲𝚡̲𝚊̲𝚖̲𝚙̲𝚕̲𝚎̲ 𝙼̲𝚎̲𝚜̲𝚜̲𝚊̲𝚐̲𝚎̲𝚜̲ :

### Spam

```text
URGENT! Your bank account is blocked. Verify OTP immediately to avoid suspension.
```

### Spam

```text
Congratulations! You won a free iPhone. Click now to claim your prize.
```

### Normal

```text
Hey bro, are you coming to class tomorrow?
```

---

## ⚠️ Important Notes

- SpamGuard is an educational/project implementation and should not be treated as a guaranteed security or fraud-prevention system.
- The rule engine is designed around common SMS scam patterns and may produce false positives or false negatives.
- The frontend currently connects to `http://127.0.0.1:8000` by default, so deployment to another host requires changing the API base URL.

---

## 🔮 Possible Future Improvements

- 🔐 User authentication and accounts
- ☁️ Cloud deployment
- 📈 Analytics dashboard
- 🌍 Multilingual spam detection
- 🧪 Larger and more diverse training datasets
- 🗄️ Persistent server-side detection history
- 📱 Dedicated mobile interface
- 🧠 More advanced transformer-based NLP models
- 🔒 Production CORS and API security configuration

---

## 👨‍💻 Author

**Aditya Prasad**

Built as a machine-learning and web-development mini project with Python, FastAPI and NLP.

---

## ⭐ Support the Project

If you find **SpamGuard** useful or interesting, consider giving the repository a ⭐ on GitHub.

---

<p align="center">
  <b>🛡️ SpamGuard</b><br>
  <sub>Detect suspicious messages. Stay safer.</sub>
</p>
