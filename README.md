# LangChain-RAG-PDF-Assistant

A practical, lightweight QA bot that allows you to chat with your PDF documents.

I built this project to implment a pragmatic RAG (Retrieval-Augmented Generation) pipeline using entirely open-source tools. Instead of relying on closed APIs, this solution leverages **LangChain** for orchestration, **ChromaDB** for local vector storage, and **Meta's Llama 3.1** (via HuggingFace) for inference.

It serves as a clean, working example of how to build a document assistant that balances performance with cost-efficiency.

## Features

- **Document Ingestion**: Loads and processes PDF documents.
- **Text Splitting**: Uses `RecursiveCharacterTextSplitter` to chunk documents for optimal retrieval.
- **Vector Search**: Embeds text using `sentence-transformers/all-MiniLM-L6-v2` and stores vectors in `ChromaDB`.
- **LLM Integration**: Uses Meta's `Llama-3.1-8B-Instruct` model via HuggingFace Inference API for generating answers.
- **Web Interface**: Provides a user-friendly chat interface using `Gradio`.

## Prerequisites

- Python 3.11 or higher
- A HuggingFace Account with an API Token

## Installation

1.  **Clone the repository**:
    ```bash
    git clone <your-repo-url>
    cd my-project
    ```

2.  **Create and activate a virtual environment** (recommended):
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## Configuration

1.  Create a `.env` file in the root directory of the project:
    ```bash
    touch .env
    ```

2.  Add your HuggingFace API Token to the `.env` file:
    ```env
    HUGGINGFACEHUB_API_TOKEN=your_huggingface_api_token_here
    ```

## Usage

Run the application:

```bash
python main.py
```

This will launch a Gradio interface in your web browser (usually at `http://localhost:7860`).

1.  **Upload a PDF**: Drag and drop or click to upload a PDF file.
2.  **Ask a Question**: Type your question in the text box.
3.  **Get Answer**: The bot will retrieve relevant context from the PDF and generate an answer.

## Project Structure

- `main.py`: The main application script containing the RAG pipeline and Gradio interface.
- `requirements.txt`: List of Python dependencies.
- `.env`: Configuration file for API keys (not committed).
