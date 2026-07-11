# 📚 Book-RAG: Retrieval-Augmented Generation for Roald Dahl Books

A Retrieval-Augmented Generation (RAG) application that allows users to ask natural language questions about a collection of Roald Dahl books. Instead of relying solely on an LLM's internal knowledge, the system retrieves the most relevant passages from the books and uses them as context to generate accurate, grounded answers.

---

## 🚀 Features

* 📄 Load multiple PDF books
* ✂️ Split documents into semantic chunks
* 🧠 Generate embeddings using Sentence Transformers
* 🗂️ Store embeddings in ChromaDB
* 🔍 Perform semantic similarity search
* 🤖 Generate context-aware answers using Groq LLM
* ⚡ Fast retrieval and response generation

---

## 🛠️ Tech Stack

* **Python**
* **LangChain**
* **Sentence Transformers**
* **ChromaDB**
* **Groq API**
* **Hugging Face Embeddings**

---

## 🏗️ Project Architecture

```text
                 PDF Books
                     │
                     ▼
            PDF Document Loader
                     │
                     ▼
              Text Chunking
                     │
                     ▼
        Sentence Transformer Embeddings
                     │
                     ▼
               Chroma Vector DB
                     │
                     ▼
            Semantic Retrieval
                     │
                     ▼
          Relevant Context Chunks
                     │
                     ▼
                Groq LLM
                     │
                     ▼
             Context-Aware Answer
```

---

## 📂 Project Structure

```text
Book-RAG/
│
├── Books/                  # Place your PDF books here (not included)
├── src/
│   ├── rag_system.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## ⚙️ How It Works

### 1. Load PDFs

The application reads all PDF files from the `Books` directory using LangChain's PDF loader.

### 2. Chunk Documents

Each document is split into smaller overlapping chunks to improve retrieval quality.

### 3. Generate Embeddings

Each chunk is converted into a dense vector representation using a Sentence Transformer embedding model.

### 4. Store in ChromaDB

The generated embeddings, metadata, and document chunks are stored in a Chroma vector database.

### 5. Retrieve Relevant Context

When a user asks a question, the query is embedded and compared against stored document embeddings to retrieve the most relevant chunks.

### 6. Generate Final Answer

The retrieved context is passed to a Groq-hosted LLM, which generates an answer grounded in the retrieved passages.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Book-RAG.git
cd Book-RAG
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

### Windows

```bash
venv\Scripts\activate
```

### macOS/Linux

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Usage

1. Place your PDF books inside the `Books/` folder.
2. Run the document processing pipeline.
3. Build the vector database.
4. Ask questions about the books.

Example:

```text
Question:
Who is Matilda?

Answer:
Matilda is an exceptionally intelligent young girl who develops extraordinary abilities while overcoming difficult circumstances...
```

---

## 📈 Future Improvements

* Hybrid Search (BM25 + Dense Retrieval)
* Cross-Encoder Reranking
* Conversational Memory
* Metadata Filtering
* Streaming Responses
* Web Interface using Streamlit or Gradio
* Evaluation Metrics (Precision@K, Recall@K)
* Docker Support
* Multi-Document Collections
* Agentic RAG using LangGraph

---

## 📚 Learning Outcomes

This project helped me understand:

* Retrieval-Augmented Generation (RAG)
* Vector Databases
* Semantic Search
* Document Chunking Strategies
* Embedding Models
* Prompt Engineering
* Context Injection
* LLM Integration using Groq
* Building end-to-end AI applications with LangChain

---

## ⚠️ Note

This repository does **not** include the original Roald Dahl PDF books due to copyright restrictions.

To use the project, add your own legally obtained PDF files to the `Books/` directory before building the vector database.

---

## 🤝 Contributions

Contributions, suggestions, and improvements are always welcome. Feel free to fork the repository, open an issue, or submit a pull request.

---

## 📬 Connect

If you have suggestions or would like to discuss AI, RAG systems, or LLMs, feel free to connect with me on LinkedIn or reach out through GitHub.

If you found this project useful, consider giving it a ⭐ on GitHub!
