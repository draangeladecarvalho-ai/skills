---
name: private-pdf-ai
description: Use when installing or using entrenology1/private-pdf-ai for private offline PDF search and source-cited answers with Ollama.
---

# Private PDF AI

Source: https://github.com/entrenology1/private-pdf-ai

## Purpose

Help users index local PDF text, search it with BM25, and optionally ask a locally running Ollama model for source-cited answers. Documents remain on the user's computer.

## Requirements

- Python 3.10 or newer.
- Ollama for AI-generated answers.
- Python packages: `pypdf`, `scikit-learn`, and `numpy`.
- PDFs containing real text. Scanned image PDFs require OCR before indexing, such as OCRmyPDF.
- The default model is `llama3.2`; pull it with `ollama pull llama3.2`.

## Setup

Linux:

```bash
git clone https://github.com/entrenology1/private-pdf-ai.git
cd private-pdf-ai
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ollama pull llama3.2
mkdir -p pdfs
```

On Windows, use `py` instead of `python` if Python is not on `PATH`. On macOS, activate the virtual environment in each new terminal.

## Usage

```bash
python brain.py index pdfs
python brain.py ask "What is this document about?"
python brain.py search "two or three words"
python brain.py peek pdfs/my-document.pdf
```

Rebuild the index whenever PDFs are added or changed:

```bash
python brain.py index pdfs
```

Use `OLLAMA_MODEL` to select another installed model:

```bash
OLLAMA_MODEL=mistral python brain.py ask "..."
```

On Windows PowerShell:

```powershell
$env:OLLAMA_MODEL="mistral"
python brain.py ask "..."
```

## Behavior and troubleshooting

- `brain.py` extracts text, splits pages into overlapping chunks, builds a BM25 index, and saves `brain_index.pkl` locally.
- `ask` sends only the best matching passages and the question to Ollama at `http://localhost:11434/api/chat`.
- `search` works without Ollama and still reports matching passages.
- If Ollama is unavailable or the model is missing, the program returns matching passages and explains how to start Ollama or pull the model.
- Keep the index and PDFs local. Be cautious if placing this project in a synchronized folder or exposing Ollama to a network interface.
