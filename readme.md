# RAG with LlamaIndex

This project demonstrates a simple Retrieval-Augmented Generation (RAG) workflow using LlamaIndex, Hugging Face embeddings, ChromaDB, and the Groq-hosted `llama-3.1-8b-instant` model.

The project has two notebooks:

- `llamaindex_rag_ingestion.ipynb` loads PDF documents, splits them into chunks, creates embeddings, and stores them in a persistent ChromaDB vector database.
- `llamaindex_rag_retrieval.ipynb` loads the vector database and uses it to answer questions grounded in the documents.

## How It Works

1. PDF files are read from `docs_dir/`.
2. Documents are split into 1024-character chunks with 50-character overlap.
3. Hugging Face embeddings are generated for each chunk.
4. Chunks and embeddings are stored in `vector_db/` using ChromaDB.
5. A user question is embedded and matched against the closest stored chunks.
6. Groq's Llama 3.1 model generates an answer using the retrieved chunks as context.
7. The retrieval notebook prints the answer and, in one example, the source PDF names.

## Project Structure

```text
RAG_with_LlamaIndex/
|-- docs_dir/
|   |-- 6. Evolution.pdf
|   `-- 12. Ecosystem.pdf
|-- vector_db/
|   |-- chroma.sqlite3
|   `-- <collection-data-files>/
|-- llamaindex_rag_ingestion.ipynb
|-- llamaindex_rag_retrieval.ipynb
|-- requirements.txt
|-- .env.example
|-- .env                     # Local secrets; not committed
`-- readme.md
```

## Requirements

- Windows 10 or 11
- Python 3.11 or 3.12; the project notebook metadata uses Python 3.12.9
- VS Code with the Python and Jupyter extensions
- Internet access for:
  - Installing Python packages
  - Downloading the default Hugging Face embedding model
  - Calling the Groq API
- A Groq API key

Main Python packages used by the project:

```text
llama-index
llama-index-llms-groq
llama-index-embeddings-huggingface
chromadb
llama-index-vector-stores-chroma
python-dotenv
nltk
ipykernel
```

The PDF reader may also require a PDF parsing package such as `pypdf`.

## Setup Instructions

### 1. Open the project

Open this project folder in VS Code:

```powershell
cd "C:\Users\gajanan\Downloads\Generative AI from scratch\vs_code_practice\RAG_with_LlamaIndex"
code .
```

### 2. Create a virtual environment

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Confirm that the prompt shows `(.venv)`.

### 3. Install dependencies

The notebook ingestion file installs `requirements.txt`. For a repeatable setup from the terminal, install the project and supporting packages explicitly:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install python-dotenv nltk ipykernel pypdf
python -m ipykernel install --user --name rag-llamaindex --display-name "Python (RAG LlamaIndex)"
```

### 4. Configure the Groq API key

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Open `.env` and replace the empty value:

```env
GROQ_API_KEY=your_actual_groq_api_key
```

Do not commit `.env` or share the API key. `.env` is already covered by `.gitignore`.

## Prepare the Documents

Place PDF or other supported document files in `docs_dir/`.

The current project contains:

- `6. Evolution.pdf`
- `12. Ecosystem.pdf`

## Run the Application

This project runs as Jupyter notebooks rather than a standalone web or command-line application.

### Step 1: Ingest documents

1. Open `llamaindex_rag_ingestion.ipynb`.
2. Select the `Python (RAG LlamaIndex)` kernel, or another kernel using the `.venv` environment.
3. Run the cells from top to bottom.

The ingestion notebook:

- Downloads required NLTK data
- Loads files from `docs_dir/`
- Creates text chunks
- Creates embeddings
- Stores the index in `vector_db/`

Re-run this notebook after adding or changing documents. Existing collection data may remain in ChromaDB, so remove `vector_db/` before a clean re-ingestion when a full rebuild is required.

### Step 2: Query the documents

1. Open `llamaindex_rag_retrieval.ipynb`.
2. Select the same kernel used during ingestion.
3. Run the cells from top to bottom.
4. Change the question in the query cell if needed:

```python
response = query_engine.query(
    "What does the document say about adaptive radiation?"
)
print(response.response)
```

The query engine retrieves the three nearest chunks (`similarity_top_k=3`) and passes them to the Groq LLM.

## Configuration

The main settings are located in the notebooks:

| Setting | Location | Current value |
|---|---|---|
| Groq model | Retrieval notebook | `llama-3.1-8b-instant` |
| Embedding model | Both notebooks | Hugging Face default used by `HuggingFaceEmbedding()` |
| Chunk size | Ingestion notebook | `1024` |
| Chunk overlap | Ingestion notebook | `50` |
| Retrieved chunks | Retrieval notebook | `3` |
| Collection name | Both notebooks | `documents_collection` |
| Vector database path | Both notebooks | `./vector_db` |
| Documents path | Ingestion notebook | `./docs_dir` |

## Re-run and Reset

To rebuild the vector database:

1. Stop the notebook kernels.
2. Delete or move the `vector_db/` directory.
3. Run every cell in `llamaindex_rag_ingestion.ipynb`.
4. Run `llamaindex_rag_retrieval.ipynb`.

In VS Code, stop running kernels from the notebook toolbar or the Jupyter panel.

## Troubleshooting

### `GROQ_API_KEY` is missing

Make sure `.env` exists in the project root and contains a valid key:

```text
GROQ_API_KEY=your_actual_groq_api_key
```

### Module not found

Verify the virtual environment and kernel:

```powershell
python -m pip install -r requirements.txt
python -m pip install python-dotenv nltk ipykernel pypdf
```

Then select the `.venv` or `Python (RAG LlamaIndex)` kernel in VS Code.

### Hugging Face model download fails

Check internet access and proxy settings. The first embedding run may take longer because it downloads the model.

### The retrieval notebook cannot find the collection

Run `llamaindex_rag_ingestion.ipynb` first and confirm that `vector_db/chroma.sqlite3` and a collection directory exist.

### Stale answers or duplicate document data

Reset `vector_db/` as described in Re-run and Reset, then run ingestion again.