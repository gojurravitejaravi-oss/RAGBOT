# 🤖 RAGBOT - Ask Questions From Your PDF

RAGBOT is a Retrieval-Augmented Generation (RAG) app built with Python and Streamlit.
Upload a PDF, ask a question, and get two answers: one from your PDF and one from Google Gemini.

## ✨ Features
- Upload any text-based PDF at runtime
- Question-wise chunking (Q1., Q2. ...), with long text split into overlapping chunks
- Semantic search with SentenceTransformer and FAISS (cosine similarity)
- **Answer from PDF:** Gemini is instructed to use only the top 3 retrieved chunks
- **Answer from model:** Gemini answers from its own knowledge
- View the retrieved chunks and their similarity scores

## 🧠 How It Works
1. Extract text from the PDF (PyMuPDF)
2. Split the text into chunks
3. Create embeddings (`all-MiniLM-L6-v2`)
4. Find the 3 closest chunks (FAISS)
5. Generate answers (`gemini-flash-latest`)

## 🛠️ Tech Stack
Python · Streamlit · PyMuPDF · SentenceTransformers · FAISS · Google Gemini API

## 🚀 Run Locally
```bash
git clone https://github.com/gojurravitejaravi-oss/RAGBOT.git
cd RAGBOT
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml`:
```toml
GEMINI_API_KEY = "your-api-key"
```

Then run:
```bash
streamlit run ragbot.py
```

## ☁️ Deploy on Streamlit Community Cloud
1. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub
2. Create an app from this repo, with `ragbot.py` as the main file
3. In **Advanced settings → Secrets**, add `GEMINI_API_KEY = "your-api-key"`
4. Click **Deploy**

## ⚠️ Limitations
- Scanned or handwritten image PDFs are not supported (no OCR)
- Retrieved PDF text and your question are sent to the Gemini API
- AI answers can be wrong, so verify important information

## 👤 Author
[gojurravitejaravi-oss](https://github.com/gojurravitejaravi-oss)
