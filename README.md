# 📄 IntelliDoc

**IntelliDoc** is a conversational AI application that enables users to interact with PDF documents using Retrieval-Augmented Generation (RAG). Built with Streamlit and LangChain, it allows you to upload PDFs and ask questions while maintaining context through chat history.

---

## 🚀 Features

* 📂 Upload multiple PDF files
* 💬 Ask questions in natural language
* 🧠 Context-aware responses using chat history
* 🔍 Semantic search with embeddings
* 🗂️ Session-based conversation memory
* ⚡ Fast inference using Groq LLM

---

## 🏗️ Tech Stack

* **Frontend:** Streamlit
* **LLM:** Groq (Gemma2-9b-It)
* **Embeddings:** HuggingFace (all-MiniLM-L6-v2)
* **Vector Database:** Chroma
* **Framework:** LangChain

---

## 📌 Project Workflow

1. **Upload PDFs**

   * Users upload one or more PDF documents.

2. **Document Processing**

   * PDFs are loaded using PyPDFLoader.
   * Text is split into chunks using RecursiveCharacterTextSplitter.

3. **Embedding Creation**

   * Text chunks are converted into embeddings using HuggingFace models.

4. **Vector Storage**

   * Embeddings are stored in Chroma for efficient retrieval.

5. **RAG Pipeline**

   * Queries are reformulated using chat history.
   * Relevant chunks are retrieved.
   * LLM generates concise answers.

6. **Chat History**

   * Maintains session-based conversational memory.

---

## 🛠️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/your-username/intellidoc.git
cd intellidoc
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Setup Environment Variables

Create a `.env` file and add:

```env
HF_TOKEN=your_huggingface_token
```

---

## ▶️ Run Application

```bash
streamlit run app.py
```

---

## 🔑 How to Use

1. Enter your **Groq API Key**
2. Set a **Session ID** (or use default)
3. Upload PDF files
4. Ask questions about the documents
5. Continue conversation with context-aware follow-ups

---

## 📸 Use Cases

* 📚 Academic research assistant
* 📄 Document analysis
* 🧾 Legal/contract review
* 📖 Study tool for PDFs

---

## ⚠️ Limitations

* Depends on document quality
* Large files may slow processing
* Requires external API keys

---

## 🔮 Future Enhancements

* Support for DOCX, TXT files
* Persistent database storage
* Authentication system
* UI improvements
* Streaming responses

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.
