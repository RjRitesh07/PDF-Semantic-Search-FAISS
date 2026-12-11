# 📄 PDF Document Indexing & Semantic Search with FAISS & LangChain

A Python-based Retrieval-Augmented Generation (RAG) pipeline that extracts text from PDF documents, splits it into manageable chunks, generates dense vector embeddings using Hugging Face, and stores them in a local FAISS vector database for fast semantic similarity search.

---

## 🚀 Features

* **PDF Text Extraction:** Uses `PyMuPDF` (`fitz`) to extract text page-by-page while preserving page numbers and source metadata.
* **Smart Text Chunking:** Implements LangChain's `RecursiveCharacterTextSplitter` to break text into overlapping chunks (`chunk_size=500`, `chunk_overlap=100`) to maintain semantic context.
* **Local Embeddings:** Generates 384-dimensional vector embeddings using the lightweight and efficient `sentence-transformers/all-MiniLM-L6-v2` model via `langchain-huggingface`.
* **Vector Storage:** Indexes text chunks and metadata into a local **FAISS** (Facebook AI Similarity Search) vector store for persistent offline retrieval.
* **Semantic Search:** Enables natural language querying to retrieve the top-$k$ most relevant document passages.

---

## 🛠️ Tech Stack

* **Python 3.10+**
* **PyMuPDF (`fitz`)** – PDF parsing and text extraction
* **LangChain (`langchain-core`, `langchain-community`, `langchain-text-splitters`, `langchain-huggingface`)** – Document structuring, chunking, and vector store orchestration
* **Sentence-Transformers** – Embedding generation (`all-MiniLM-L6-v2`)
* **FAISS (`faiss-cpu`)** – Local vector similarity search and storage

---

## 📂 Project Structure

```text
├── Data/
│   └── researchppr.pdf         # Sample PDF document used for indexing
├── vectorstore/                # Generated local FAISS index (created after running)
│   ├── index.faiss
│   └── index.pkl
├── pdf_semantic_search.ipynb   # Main Jupyter Notebook with step-by-step pipeline
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install the required dependencies:**
   ```bash
   pip install pymupdf langchain-community langchain-huggingface langchain-text-splitters langchain-core sentence-transformers faiss-cpu jupyter
   ```

---

## 💻 Usage

1. Place your target PDF inside a `Data/` directory (or update the `pdf_path` variable in the notebook to point to your file—note: using relative paths like `"Data/researchppr.pdf"` is recommended for portability).
2. Open `pdf_semantic_search.ipynb` in Jupyter Notebook or VS Code.
3. Run the cells sequentially to:
   * Extract text from the PDF.
   * Split the text into 41 overlapping chunks.
   * Generate 384-dimensional embeddings.
   * Save the FAISS index locally to the `vectorstore/` folder.
   * Run similarity queries (e.g., *"What are the scope of Machine learning and Artificial Intelligence?"*).

---

## 📝 Future Improvements

* [ ] Migrate from `fitz` to `import pymupdf` to resolve deprecation warnings.
* [ ] Integrate an LLM (e.g., Gemini, OpenAI, or Ollama) to generate full conversational answers from the retrieved chunks.
* [ ] Add a Streamlit or Gradio web UI for interactive PDF uploading and querying.
