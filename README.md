# RepoGuide – AI-Powered GitHub Repository Assistant

RepoGuide is an AI-powered application that helps developers understand GitHub repositories by asking questions in natural language.

It uses **Retrieval-Augmented Generation (RAG)** to find relevant code and documentation and generate answers using AI, along with source-file references.

## Features

- Load public GitHub repositories using their URLs.
- Extract and filter useful source-code and documentation files.
- Split files into smaller text chunks.
- Generate embeddings using Sentence Transformers.
- Search relevant content using FAISS.
- Generate answers using Google Gemini with Groq fallback.
- Display source-file references.
- Store and manage chat history using SQLite.

## How It Works

1. **Load Repository:** Download a public GitHub repository.
2. **Process Files:** Extract, filter, and split files into chunks.
3. **Generate Embeddings:** Convert text chunks into vectors using `all-MiniLM-L6-v2`.
4. **Vector Search:** Store and search embeddings using FAISS.
5. **Retrieve Context:** Find the top 3 relevant chunks for a question.
6. **Generate Answer:** Use Gemini or Groq to generate an answer based on the retrieved content.

## Architecture

```text
GitHub Repository
       |
       v
 File Extraction
       |
       v
 File Filtering
       |
       v
 Text Chunking
       |
       v
 Embeddings
       |
       v
   FAISS
       |
User Question
       |
       v
 Relevant Chunks
       |
       v
  Gemini / Groq
       |
       v
Answer + Source Files
```

**Chat History:** Stored separately in a local SQLite database (`repoguide_history.db`).

## Technology Stack

- **Language:** Python
- **Frontend:** Streamlit
- **Embeddings:** Sentence Transformers
- **Vector Search:** FAISS
- **LLMs:** Google Gemini, Groq
- **Database:** SQLite

## Installation

```bash
git clone https://github.com/srija-2345/RepoGuide.git
cd RepoGuide
pip install -r requirements.txt
streamlit run app.py
```

Configure the required API keys before running the application.

## Limitations

- Supports public repositories and `main`/`master` branches.
- Applies file-size and repository-size limits.
- FAISS index is stored in memory.
- AI-generated answers may sometimes be inaccurate.

## Future Improvements

- Syntax-aware code chunking.
- Hybrid search and reranking.
- Better repository relationship analysis.
- Persistent vector storage.
- Retrieval and answer quality evaluation.
