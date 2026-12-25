## Technology Stack

- **Programming Language:** Python
- **User Interface:** Streamlit
- **Repository Loading:** GitHub codeload and Requests
- **Text Processing:** Custom file filtering and text chunking
- **Embeddings:** Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector Search:** FAISS
- **LLM Integration:** Google Gemini with Groq fallback
- **Chat History Storage:** SQLite

## Project Status

RepoGuide is an implemented AI-powered GitHub Repository Knowledge Assistant.

It currently supports:

- Loading public GitHub repositories using their repository URLs.
- Extracting relevant source-code and documentation files.
- Splitting files into smaller text chunks for processing.
- Generating vector embeddings using Sentence Transformers.
- Storing and searching embeddings using FAISS.
- Retrieving relevant repository content to answer user questions using RAG.
- Generating AI-powered answers using Google Gemini with Groq fallback.
- Displaying source-file references to help users verify answers.
- Providing an interactive Streamlit interface.
- Storing, retrieving, and deleting chat history using a local SQLite database.

## Chat Storage

Chat history is stored in a local SQLite database file named `repoguide_history.db`. No external database service or database credentials are required. On hosted platforms, local files may be removed when the app restarts or is redeployed, so this storage is best for development or temporary chat history.
