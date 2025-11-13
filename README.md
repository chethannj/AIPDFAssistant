# AIPDFAssistant

**Turn any PDF into AI-powered study notes** using **Python + ChatGPT + Streamlit**.  
This beginner-friendly project extracts text from uploaded PDFs, sends the text to the OpenAI Chat API, and returns clean, structured study notes that can be previewed and downloaded.

> Note: The repository currently has no files—this README will guide you to set up the app locally. :contentReference[oaicite:1]{index=1}

---

## Features

- Upload any selectable-text PDF (text-based, not scanned)
- Extract text page-by-page using `PyPDF2`
- Generate concise, structured notes with ChatGPT (via OpenAI API)
- Streamlit-based web UI: preview and download notes
- Optional topic hint to guide summarization
- Beginner-friendly code and instructions

---

## Demo PDFs (optional)
You can test the app with small demo PDFs (text-based). Example demos include:
- `sample_textbook.pdf` — Intro to Machine Learning
- `sample_research.pdf` — Quantum Computing Overview
- `sample_notes.pdf` — Basics of Photosynthesis

*(Add these to the repo or use your own PDFs for testing.)*

---

## Quickstart (local development)

### Prerequisites
- Python 3.8+
- pip

### 1. Clone the repo
```bash
git clone https://github.com/chethannj/AIPDFAssistant.git
cd AIPDFAssistant
2. Create a virtual environment (recommended)
bash
Copy code
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
3. Install dependencies
bash
Copy code
pip install -r requirements.txt
Recommended requirements.txt:

shell
Copy code
streamlit
openai>=1.0.0
PyPDF2
python-dotenv
Environment variables (OpenAI API key)
Create a file named .env in the project root with this content:

ini
Copy code
OPENAI_API_KEY=sk-...
Do not commit .env to GitHub. It contains your secret key.

The app uses python-dotenv to load this key automatically. Alternatively, you can set the OPENAI_API_KEY environment variable directly.

Run the Streamlit app
Start the app with:

bash
Copy code
streamlit run app.py