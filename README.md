# 🤖 RAGBOT: Ask Questions From Your PDF

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ragbot-a6gpcxapitkcacrje4xswl.streamlit.app/)

RAGBOT is a Retrieval-Augmented Generation (RAG) app built with Python and Streamlit. Upload a PDF, ask a question, and compare two answers: one grounded in your PDF and one from Google Gemini's general knowledge.

🔗 **Live Demo:** https://ragbot-a6gpcxapitkcacrje4xswl.streamlit.app/

## ✨ Features
- 📄 Upload a text-based PDF at runtime
- ✂️ Question-wise chunking (`Q1.`, `Q2.` ...) with overlapping chunks for long text
- 🔍 Semantic search using SentenceTransformer and FAISS (cosine similarity)
- 🎯 **Answer from PDF:** Gemini is instructed to use only the top 3 retrieved chunks
- 🧠 **Answer from model:** Gemini answers from its own knowledge
- 🔁 Retries and switches to backup models when one is unavailable
- 🔎 Shows retrieved chunks with similarity scores

## 💡 Example
**PDF:** Advanced Communication Skills class notes
**Question:** What are the types of tone?

| Source | Answer |
|---|---|
| PDF | Formal, Informal, Polite, Assertive, Aggressive, Sarcastic |
| Gemini | A detailed explanation grouped into categories such as positive, critical, formal and informal tones |

## 🧠 How It Works
```mermaid
flowchart LR
    A[Upload PDF] --> B[Extract text] --> C[Chunk] --> D[Embed] --> E[FAISS index]
    Q[Question] --> E
    E --> F[Top 3 chunks] --> G[Gemini: PDF answer]
    Q --> G
    Q --> H[Gemini: model answer]
```

## 🛠️ Tech Stack
| Component | Tool |
|---|---|
| Frontend | Streamlit |
| PDF extraction | PyMuPDF |
| Embeddings | `all-MiniLM-L6-v2` |
| Vector search | FAISS |
| LLM | `gemini-3.8-flash` |
| Backup models | `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite` |

## 📁 Project Structure
```
RAGBOT/
├── ragbot.py          # Streamlit app
├── requirements.txt   # Dependencies
└── README.md
```

## 🚀 Run Locally
```bash
git clone https://github.com/gojurravitejaravi-oss/RAGBOT.git
cd RAGBOT
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` and never commit it:
```toml
GEMINI_API_KEY = "your-api-key"
```

Start the app:
```bash
streamlit run ragbot.py
```

## ☁️ Deploy on Streamlit Community Cloud
1. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub
2. Create an app from this repo with `ragbot.py` as the main file
3. Under **Advanced settings → Secrets**, add your `GEMINI_API_KEY`
4. Click **Deploy**

## ⚠️ Limitations
- Scanned or handwritten image PDFs are not supported (no OCR)
- Retrieved PDF text and your question are sent to the Gemini API
- AI answers can be wrong, so verify important information

## 🔮 Future Improvements
- OCR for scanned PDFs
- Multiple PDF upload
- Chat history
- Page numbers as sources

## 👤 Author
**GitHub:** [@gojurravitejaravi-oss](https://github.com/gojurravitejaravi-oss)

⭐ If you find this project useful, give it a star!
