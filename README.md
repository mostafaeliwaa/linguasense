# 🗣️ LinguaSense — Multilingual Sentiment Analysis & BI Chatbot

**LinguaSense** turns raw customer reviews into business insight. It scrapes Amazon reviews, classifies sentiment from **text or voice in Arabic or English**, and lets you **chat with your customers' feedback** through a RAG-powered business-intelligence assistant.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![DistilBERT](https://img.shields.io/badge/🤗%20DistilBERT-fine--tuned-yellow)
![Whisper](https://img.shields.io/badge/Whisper-speech--to--text-black)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C)
![Ollama](https://img.shields.io/badge/Ollama-Llama%203.1-white)

## Features

**1. Sentiment analysis (text & voice)**
- Fine-tuned **DistilBERT** binary classifier (positive / negative) trained on a large cleaned Amazon-reviews corpus.
- Speak your review — **Whisper** transcribes it.
- Arabic input is auto-translated to English before classification.

**2. Business-intelligence chatbot (RAG)**
- Reviews are embedded and indexed in **FAISS**.
- A local **Llama 3.1 8B** (via Ollama) answers questions grounded in the retrieved reviews, e.g.
  *"What problems did my customers face with the product, and how should I fix them?"*

**3. Review scraper**
- `scraper.py` collects review title, text, rating and date from Amazon product pages into a DataFrame.

## Pipeline

```
Amazon reviews ──► cleaning (Polars) ──► DistilBERT fine-tuning ──► sentiment
       │
       └──► embeddings ──► FAISS index ──► Llama 3.1 (Ollama) ──► BI answers
Voice ──► Whisper ──► (Arabic → English) ──┘
```

## Run it

```bash
pip install -r requirements.txt
ollama pull llama3.1:8b-instruct-q8_0
streamlit run chat.py
```

Place the fine-tuned model in `FinetunedModel/` (produced by `notebooks/02_sentiment_model_distilbert.ipynb`).

## Project structure

```
├── chat.py                     # Streamlit app: sentiment + BI chatbot
├── scraper.py                  # Amazon review scraper
└── notebooks/
    ├── 01_amazon_reviews_cleaning.ipynb
    ├── 02_sentiment_model_distilbert.ipynb
    └── 03_rag_reviews_chatbot.ipynb
```

Built as a **DEPI (Digital Egypt Pioneers Initiative) graduation project**.

---
Built by **Mostafa Eliwa** · [GitHub](https://github.com/mostafaeliwaa)
