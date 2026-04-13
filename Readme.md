<div align="center">
    <img src="assets/logo.png" alt="ArxivLens Logo" width="120">
    <h1>🔍 ArxivLens</h1>
    <p><strong>Intelligent arXiv Curation & RAG-Powered Research Assistant</strong></p>
    <p>If you find this project useful, please consider giving it a ⭐ on GitHub!</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://streamlit.io/)
[![arXiv](https://img.shields.io/badge/arXiv-Research-B31B1B.svg)](https://arxiv.org/)

    <img src="assets/banner.png" alt="ArxivLens Banner" width="100%">
</div>

---

## 🌟 Overview

**ArxivLens** is a professional-grade research tool that simplifies the process of discovering, curating, and analyzing scientific papers from arXiv. By combining the power of **Weighted Keyword Scoring** with a robust **RAG (Retrieval-Augmented Generation)** pipeline, ArxivLens allows you to build custom research datasets and chat with them in real-time.

### Why ArxivLens?
- **Precision Discovery**: Don't just search; rank papers based on relevance to your specific research interests.
- **Automated Pipeline**: From arXiv ID to vector database in minutes. Automated PDF downloading, text extraction, and chunking.
- **Contextual Intelligence**: Ask complex questions about your curated dataset and get answers cited directly from the papers.

---

## 🚀 Key Features

- **🎯 Weighted Relevance Scoring**: Apply custom weights to keywords and categories to prioritize the most relevant research.
- **🏗️ Automated RAG Pipeline**: Uses **PyMuPDF** for high-fidelity text extraction and **tiktoken** for precise chunking.
- **⚡ High-Performance Vector Search**: Leverages **FAISS** index for millisecond retrieval over thousands of document chunks.
- **🤖 AI-Powered Synthesis**: Integrates with **Google Gemini** (via OpenAI SDK) to provide intelligent summaries and answers.
- **📦 Portable Datasets**: Export your curated PDFs and metadata as a single ZIP archive for offline use or sharing.

---

## 🛠️ Tech Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Search API**: [arXiv API](https://arxiv.org/help/api/index)
- **Embeddings**: [Sentence-Transformers](https://sbert.net/) (`all-MiniLM-L6-v2`)
- **Vector DB**: [FAISS](https://github.com/facebookresearch/faiss)
- **LLM**: [Google Gemini 1.5](https://aistudio.google.com/)
- **PDF Processing**: [PyMuPDF (fitz)](https://pymupdf.readthedocs.io/)

---

## 🗺️ Architecture

```mermaid
graph TD
    A[User Input: Keywords/Categories] --> B[arXiv API Search]
    B --> C[Relevance Scoring Engine]
    C --> D[Top Paper Selection]
    D --> E[PDF Downloader]
    E --> F[PyMuPDF Text Extraction]
    F --> G[tiktoken Chunking]
    G --> H[SentenceTransformer Embeddings]
    H --> I[FAISS Vector Index]
    I --> J[Streamlit RAG Chat Interface]
    J --> K[Gemini 1.5 Pro/Flash]
    K --> L[Cited Research Answers]
```

---

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/iamsaimehar/ArxivLens.git
cd ArxivLens
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the App
```bash
streamlit run ai_research_assistant.py
```

---

## 📖 Usage Guide

1. **Configure Search**: Select research categories and add custom phrases. Adjust the weight and year range.
2. **Build Dataset**: Click **"Build Dataset"**. ArxivLens will fetch metadata, download PDFs, and build the vector index.
3. **Chat**: Use the chat interface at the bottom to ask questions like *"What are the current limitations of Mamba architectures mentioned in these papers?"*
4. **Export**: Use the sidebar to download your curated data as a ZIP file.

---

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
    <p>Built with ❤️ for the Research Community</p>
    <sub>"The lens through which you see the future of research."</sub>
</div>