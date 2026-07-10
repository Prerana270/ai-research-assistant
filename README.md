# 🧠 ResearchMind AI

An intelligent **Retrieval-Augmented Generation (RAG)** application that enables users to upload research papers and interact with them through natural language. The system retrieves relevant document context using vector embeddings and generates accurate, context-aware responses with Large Language Models.

---

## ✨ Key Features

- 📄 Upload and analyze PDF research papers
- 💬 Ask questions in natural language
- 🔎 Semantic document retrieval
- 🤖 AI-powered contextual responses
- 🌍 Optional web search for additional information
- 📚 Multi-session chat support
- ⚡ High-performance vector search using Qdrant
- 🎯 Simple and intuitive Streamlit interface

---

## 🚀 Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| Framework | Streamlit |
| AI Framework | LangChain, LangGraph |
| LLM | OpenAI GPT |
| Vector Database | Qdrant |
| Embeddings | OpenAI Embeddings |
| PDF Processing | PyMuPDF |
| Search | Tavily API |

---

## 📁 Project Structure

```
ResearchMind AI
│
├── backend/
├── documents/
├── app.py
├── pyproject.toml
├── requirements.txt
├── README.md
└── .env.example
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/AI-Research-Paper-Assistant.git
cd ResearchMind AI
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment

Create a `.env` file.

```env
OPENAI_API_KEY=your_api_key
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### Run Application

```bash
streamlit run app.py
```

---

## 🔄 Workflow

```
Research Paper
      │
      ▼
 PDF Processing
      │
      ▼
 Text Chunking
      │
      ▼
 Vector Embeddings
      │
      ▼
 Qdrant Vector Database
      │
      ▼
 Similarity Search
      │
      ▼
 Large Language Model
      │
      ▼
 Intelligent Answer
```

---

## 📌 Use Cases

- Research paper analysis
- Academic learning
- Literature review
- Technical document exploration
- Knowledge retrieval
- AI-assisted research

---

## 🔮 Future Enhancements

- Multi-document comparison
- Research paper summarization
- Citation extraction
- Voice interaction
- Export conversation
- Local LLM support
- Docker deployment

---

## 🛡️ Requirements

- Python 3.12+
- OpenAI API Key
- Qdrant Cloud Account
- Tavily API Key

---

## 📜 License

This project is developed for educational and learning purposes.
