# PDF Reader with Integrated AI Chatbot

A beginner-friendly Python app that lets you upload a PDF, read extracted text, and ask questions about the document.

## Features
- Upload a PDF file
- View text page by page
- Search the document by asking questions
- AI answers based on relevant extracted pages
- Page-number citations in answers
- Chat history and clear-chat button

## Requirements
- Python 3.10+
- OpenAI API key for AI question-answering
- Internet connection for API answers

## Setup

1. Extract the ZIP and open the `pdf_chatbot` folder in VS Code.
2. Create and activate a virtual environment:

Windows:
```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install packages:
```bash
pip install -r requirements.txt
```

4. Copy `.env.example` to `.env`, then add your OpenAI API key:
```env
OPENAI_API_KEY="your_api_key_here"
OPENAI_MODEL="gpt-5.5"
```

Keep `.env` private. Never commit or share your API key.

5. Run:
```bash
streamlit run app.py
```

## Notes
- AI API usage may cost money and is separate from a ChatGPT subscription.
- This app extracts selectable text. Scanned PDFs made of images need OCR, which is not included in this starter version.
- The app selects a few pages using basic keyword matching. For very large or complex PDFs, semantic search/embeddings would improve retrieval.
- If your account does not have access to the default model, change `OPENAI_MODEL` in `.env` to a model available to your API account.
