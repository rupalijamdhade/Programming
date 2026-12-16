# Intelligent Document Question Answering System using RAG and Large Language Models

**PUCSD – Computer Science Department, Pune University**
**Author:** Rupali Sharad Jamdhade

## Overview

This project lets you upload a PDF document and ask questions about its content. It uses a Retrieval Augmented Generation (RAG) pipeline: the PDF is split into chunks, converted into embeddings, stored in a FAISS vector database, and the most relevant chunks are sent as context to a local LLM (Llama3 via Ollama) to generate an answer. Everything runs locally.

## Technologies Used

- Python
- Streamlit (web interface)
- PyPDF2 (PDF text extraction)
- Sentence Transformers, `all-MiniLM-L6-v2` (embeddings)
- FAISS (vector similarity search)
- Ollama with Llama3 (local LLM)

## How It Works

```text
PDF Upload
    ↓
Extract Text from PDF
    ↓
Split Text into Chunks (500 chars, 100 overlap)
    ↓
Convert Chunks into Embeddings
    ↓
Store Embeddings in FAISS Vector Database
    ↓
User Asks Question
    ↓
Convert Question into Embedding
    ↓
Search Top 3 Similar Chunks
    ↓
Prepare Context
    ↓
Send Context + Question to LLM
    ↓
Generate Final Answer
```

## Prerequisites

- Python 3.9 or later
- [Ollama](https://ollama.com) installed and running
- The Llama3 model pulled in Ollama

## Installation

1. Install the Python packages:

   ```bash
   pip install streamlit PyPDF2 faiss-cpu numpy requests sentence-transformers
   ```

2. Pull and start the Llama3 model in Ollama:

   ```bash
   ollama run llama3
   ```

   Keep Ollama running in the background while using the app (it serves on `http://localhost:11434`).

## Running the Application

```bash
streamlit run PUCSD_Intelligent_Document_Question_Answering_System.py
```

Streamlit will open the app in your browser (usually at `http://localhost:8501`).

## Usage

1. Open the **Upload PDF** tab and upload a PDF file.
2. Wait for text extraction, chunking, and vector database creation to finish.
3. Type your question in the **Enter your question** box.
4. View the retrieved context (expandable section) and the generated answer.

The other tabs, **Project Flow** and **Technical Concepts**, explain the RAG architecture and the concepts used.

## Configuration

These values are set in the source file and can be changed there:

| Setting | Default | Location |
|---|---|---|
| Chunk size | 500 characters | `split_text_into_chunks` |
| Chunk overlap | 100 characters | `split_text_into_chunks` |
| Chunks retrieved | 3 | `search_relevant_chunks` (`top_k`) |
| Embedding model | `all-MiniLM-L6-v2` | `load_embedding_model` |
| LLM model | `llama3` | `ask_llm` |
| Ollama URL | `http://localhost:11434/api/generate` | `ask_llm` |

## Notes and Limitations

- Only text-based PDFs are supported. Scanned PDFs (images) need OCR first and will show "No readable text found".
- The model is instructed to answer only from the retrieved context. If the answer is not in the PDF, it replies: "I could not find the answer in the uploaded PDF."
- If you see "Ollama is not running", start Ollama and run `ollama run llama3`.
- The first run downloads the embedding model, which needs an internet connection once.

## Project Structure

```text
PUCSD_Intelligent_Document_Question_Answering_System.py   # Main Streamlit application
README.md                                                 # Project documentation
```
