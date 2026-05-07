# TRAG: Document Retrieval-Augmented Generation (RAG) Pipeline

TRAG is a lightweight, efficient Retrieval-Augmented Generation (RAG) system built with Python, LangChain, and ChromaDB. It allows users to process PDF and text documents, index them using vector embeddings, and retrieve relevant context for question answering or other generative tasks.

## Features

- **Multi-format Support**: Process and load both PDF documents (`PyMuPDF`, `pypdf`) and plain text files.
- **Vector Storage**: Efficient document embedding and storage using `ChromaDB` and `FAISS`.
- **Embeddings**: Utilizes `sentence-transformers` for high-quality, local vector embeddings.
- **LangChain Integration**: Built on top of `langchain` for seamless orchestration of models and document retrieval.

## Project Structure

```text
.
├── notebooks/         # Jupyter notebooks for testing and experimentation (PDF Loader, Document processing)
├── data/              # Data directory (ignored in git) containing PDFs, text files, and vector stores
├── main.py            # Main application entry point
├── pyproject.toml     # Project metadata and dependencies
└── requirements.txt   # Pip requirements file
```

## Installation

This project requires Python 3.12 or higher. 

First, clone this repository:
```bash
git clone https://github.com/your-username/trag.git
cd trag
```

Then, configure your virtual environment and install the dependencies:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

To start testing and processing documents, refer to the Jupyter Notebooks located in the `notebook/` directory.

```bash
python main.py
```

## License

This project is open-source and available under the MIT License.