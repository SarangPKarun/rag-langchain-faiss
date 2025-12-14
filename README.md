# RAG-LangChain Project

This project implements a Retrieval-Augmented Generation (RAG) system using LangChain, FAISS, and Ollama. It allows you to ingest documents, store their embeddings, and query them using an LLM to get summarized answers based on the context.

## Features

- **Document Loading**: Loads documents from a `data` directory (supports PDF/text).
- **Text Splitting**: Uses `RecursiveCharacterTextSplitter` from LangChain for efficient chunking.
- **Embeddings**: Uses `sentence-transformers` (default `all-MiniLM-L6-v2`) for generating embeddings.
- **Vector Store**: Uses FAISS (Facebook AI Similarity Search) for fast similarity search and persistence.
- **Retrieval & Generation**: Combines vector search with Ollama LLM (default `llama3.1`) to answer queries based on retrieved context.

## Project Structure

- `app.py`: Main entry point demonstrating usage of the pipeline.
- `src/`: Contains the core source code.
    - `data_loader.py`: Logic for loading documents from the `data/` directory.
    - `vectorstore.py`: `FaissVectorStore` class for managing the vector index.
    - `embedding.py`: `EmbeddingPipeline` for Chunking and Embedding documents.
    - `search.py`: `RAGSearch` class that orchestrates retrieval and LLM generation.
- `data/`: Directory to place your input documents.
- `faiss_store/`: Directory where the vector store index and metadata are persisted.

## Prerequisites

- **Python 3.8+**
- **Ollama**: You need to have [Ollama](https://ollama.com/) installed and running locally.

## Installation

1.  **Clone the repository** (if applicable):
    ```bash
    git clone <repository-url>
    cd rag-langchain
    ```

2.  **Create a Virtual Environment**:
    ```bash
    python -m venv .venv
    ```

3.  **Activate the Environment**:
    -   Windows:
        ```bash
        .venv\Scripts\activate
        ```
    -   macOS/Linux:
        ```bash
        source .venv/bin/activate
        ```

4.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

5.  **Setup Ollama**:
    Ensure Ollama is running and pull the required model (default is `llama3.1`):
    ```bash
    ollama pull llama3.1
    ```

## Usage

1.  **Add Documents**: Place your text or PDF files in the `data/` directory.

2.  **Run the App**:
    Execute the `app.py` script to index documents and run a sample query.
    ```bash
    python app.py
    ```

    *Note: The first run will process the documents and build the vector store in `faiss_store/`. Subsequent runs will load the existing store unless the directory is cleared.*

## Configuration

You can customize the following parameters in `src/search.py` and `src/vectorstore.py`:
-   `embedding_model`: The SentenceTransformer model to use (default: `all-MiniLM-L6-v2`).
-   `llm_model`: The Ollama model to use for generation (default: `llama3.1`).
-   `chunk_size` and `chunk_overlap`: Parameters for text splitting.

## Troubleshooting

-   **Import Errors**: Ensure all dependencies are installed from `requirements.txt`.
-   **Ollama Connection**: Ensure the Ollama service is running locally on the default port (11434).
