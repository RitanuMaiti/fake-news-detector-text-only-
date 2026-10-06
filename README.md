# Fake News Detector — Text Only

A full-stack **NLP-based fake news detection application** that analyzes news headlines or article text and predicts whether the content is **Real** or **Fake**.

The project combines a **TF-IDF + LinearSVC machine-learning pipeline** with a **FastAPI backend**, **React frontend**, and **MongoDB Atlas** for storing analysis history.

> **Important:** This application analyzes **text only**. It does not analyze images, videos, audio, or external news URLs.

---

## Features

* Analyze **news headlines or full article text**
* Machine-learning based **Real/Fake classification**
* NLP preprocessing with **TF-IDF Vectorization**
* Fast predictions through a **FastAPI REST API**
* Interactive **React.js frontend**
* MongoDB Atlas integration for storing analysis history
* Local environment variables for sensitive configuration
* Displays the model's prediction and confidence information

---

## Machine Learning

The detection pipeline uses:

* **TF-IDF (`TfidfVectorizer`)** — converts news text into numerical feature vectors based on word importance.
* **LinearSVC (`LinearSVC`)** — performs binary classification between Real and Fake news.

The trained pipeline is saved as:

```text
backend/fake_news_pipeline.pkl
```

Keeping the vectorizer and classifier together in a single pipeline ensures that incoming text goes through the same feature transformation used during training.

### Prediction Flow

```text
News Text
    │
    ▼
Text Preprocessing
    │
    ▼
TF-IDF Vectorization
    │
    ▼
LinearSVC Classifier
    │
    ▼
Real / Fake Prediction
    │
    ▼
React Frontend
```

---

## System Architecture

```text
┌──────────────────────┐
│     React Frontend   │
│                      │
│  Text Input / Result │
└──────────┬───────────┘
           │ HTTP Request
           ▼
┌──────────────────────┐
│    FastAPI Backend   │
│                      │
│   REST API / Model   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│     ML Pipeline      │
│                      │
│   TF-IDF + LinearSVC │
└──────────────────────┘
           │
           ▼
┌──────────────────────┐
│    MongoDB Atlas     │
│                      │
│   Analysis History   │
└──────────────────────┘
```

---

## Tech Stack

| Component        | Technology          |
| ---------------- | ------------------- |
| Frontend         | React.js            |
| Backend          | FastAPI             |
| Server           | Uvicorn             |
| Machine Learning | scikit-learn        |
| NLP              | TfidfVectorizer     |
| Classifier       | LinearSVC           |
| Database         | MongoDB Atlas       |
| Language         | Python / JavaScript |

---

## Project Structure

```text
fake-news-detector/
│
├── backend/
│   ├── server.py
│   ├── fake_news_pipeline.pkl
│   ├── requirements.txt
│   └── env.env
│
├── frontend/
│   └── React UI source code
│
└── README.md
```

### Backend

| File                     | Purpose                                     |
| ------------------------ | ------------------------------------------- |
| `server.py`              | FastAPI application and API endpoints       |
| `fake_news_pipeline.pkl` | Trained TF-IDF + LinearSVC ML pipeline      |
| `requirements.txt`       | Python dependencies                         |
| `env.env`                | Local environment configuration and secrets |

> `env.env` should remain local and must **not** be committed to the repository.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/RitanuMaiti/fake-news-detector-text-only-.git
cd fake-news-detector-text-only-
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create/configure your local environment file:

```text
backend/env.env
```

Add the required MongoDB and application configuration values.

**Do not commit credentials or other secrets to GitHub.**

### 4. Start the FastAPI Server

From the `backend` directory:

```bash
uvicorn server:app --reload
```

### 5. Start the Frontend

Open a new terminal and navigate to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

The application can then be accessed through the URL displayed by the React development server.

---

## API

The backend exposes REST endpoints for sending news text to the ML model and receiving the classification result.

### Example Request

```json
{
  "text": "News article text goes here..."
}
```

### Example Response

```json
{
  "prediction": "Real"
}
```

> The exact response fields depend on the current implementation in `server.py`.

---

## How It Works

1. The user enters a **headline or article body** in the React interface.
2. The frontend sends the text to the FastAPI backend.
3. FastAPI passes the text to the trained ML pipeline.
4. `TfidfVectorizer` transforms the text into numerical features.
5. `LinearSVC` classifies the input as **Real** or **Fake**.
6. The result is returned to the frontend.
7. The analysis can be stored in MongoDB Atlas for history and retrieval.

---

## Limitations

This project is intentionally **text-only**.

It does **not**:

* Verify claims against external news sources
* Analyze article images
* Analyze videos or audio
* Detect manipulated media
* Directly inspect external URLs
* Guarantee that a prediction is factually correct

The model identifies patterns learned from its training data. Therefore, predictions should be treated as **machine-learning classifications rather than definitive proof of whether a news story is true or false**.

---

## Future Improvements

Potential improvements include:

* Improved NLP preprocessing
* Experimentation with transformer-based models
* Better calibration of prediction confidence
* Larger and more diverse training datasets
* Explainable AI for highlighting influential words/features
* User authentication and personalized history
* Deployment to a cloud platform
* Automated evaluation and model monitoring

---

## Author

**Ritanu Maiti**

Computer Science & Engineering
Vellore Institute of Technology

---

## License

This project is intended for educational and research purposes.
