# 🧠 ADHD AI Tutor – AI-Powered Educational Assistant

An intelligent, AI-powered educational tutor designed to help students understand their school subjects through interactive, context-aware explanations and progressive hints.

The system combines **Large Language Models (LLMs)** with **Retrieval-Augmented Generation (RAG)** to generate educational responses grounded in textbook content rather than relying entirely on the model's internal knowledge.

---

## 🌟 Project Overview

ADHD AI Tutor is an educational assistant that helps students learn more effectively by providing:

- 📚 **Textbook-Based Answers:** Retrieves relevant information from educational PDF textbooks.
- 💬 **Interactive Explanations:** Generates simple, student-friendly explanations in Arabic.
- 💡 **Progressive Hints:** Provides three levels of hints to guide students toward solving exercises without immediately revealing the answer.
- 🔎 **Hybrid Information Retrieval:** Combines semantic search and keyword-based retrieval.
- 🎯 **Context-Aware Responses:** Considers the selected subject, grade, question, and learning context.
- 🛡️ **Safety Guardrails:** Includes safeguards for personal medical questions, urgent situations, and prompt injection attempts.

## 🏗️ System Architecture

The project follows a Retrieval-Augmented Generation (RAG) architecture.

### 1. 📄 Document Processing & Knowledge Base

Educational PDF textbooks are processed to create a searchable knowledge base.

**Processing Pipeline:**
1. Extract text from PDF documents.
2. Apply Arabic text extraction and correction.
3. Preserve page numbers, subjects, grades, and book metadata.
4. Split extracted content into smaller chunks.
5. Generate vector embeddings for each chunk.
6. Store the processed data for efficient retrieval.

**Chunking Configuration:**
- Chunk Size: 1,100 characters.
- Chunk Overlap: 160 characters.

### 2. 🔍 Hybrid Retrieval System

The system combines multiple retrieval techniques to improve the relevance of retrieved textbook passages.

**Semantic Search – Dense Retrieval**
- Model: `intfloat/multilingual-e5-base`
- Converts questions and textbook passages into multilingual vector embeddings.
- Uses FAISS for efficient similarity search.

**Keyword Search – Sparse Retrieval**
- Uses BM25 to identify relevant passages based on keyword matching.
- Helps retrieve content containing important educational terms.

**Reciprocal Rank Fusion (RRF)**
- Combines the rankings from dense and sparse retrieval.
- Produces a unified candidate ranking.

**Cross-Encoder Reranking**
- Model: `BAAI/bge-reranker-v2-m3`
- Re-evaluates retrieved question-passage pairs.
- Ranks candidates according to their relevance to the student's question.

### 3. 🤖 Large Language Model (LLM)

The main generation model is:

**`Qwen/Qwen3-4B-Instruct-2507`**

The model is responsible for generating natural-language educational explanations using the retrieved textbook context.

**Model Optimization:**
- 4-bit quantization using BitsAndBytes.
- NF4 quantization.
- FP16 computation.
- GPU acceleration through CUDA.

These optimizations help reduce GPU memory requirements during inference.

### 4. 🧑‍🏫 Intelligent Tutoring Logic

The tutoring system supports different learning interactions:

| Mode | Description |
|---|---|
| Explain | Explains educational concepts in simple language. |
| Hint | Provides progressive hints without revealing the complete solution. |
| Review | Supports reviewing a student's answer and identifying areas for improvement. |

**Progressive Hint System 💡**

Hints are delivered through three levels:

- Level 1: General guidance to help the student understand where to start.
- Level 2: More specific guidance identifying relevant information.
- Level 3: A structured next step without directly revealing the final answer.

### 5. 🛡️ Safety & Response Validation

The system includes rule-based safeguards before generating answers.

These include:
- Personal medical question detection and redirection.
- Urgent safety-related response handling.
- Prompt injection detection.
- Protection against instructions embedded in retrieved textbook content.
- Figure-dependent exercise detection.
- Arithmetic verification for supported calculations.
- Abstention when sufficient textbook evidence is unavailable.

---

## 🧰 Tech Stack & Technologies

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Qwen3-4B-Instruct-2507 |
| RAG Framework | Custom RAG Pipeline |
| Embeddings | Multilingual E5 Base |
| Vector Search | FAISS |
| Keyword Retrieval | BM25 |
| Reranking | BGE Reranker v2 M3 |
| Deep Learning | PyTorch |
| Transformers | Hugging Face Transformers |
| Quantization | BitsAndBytes |
| PDF Processing | PyMuPDF, pdfplumber |
| Data Processing | NumPy, Pandas |
| Execution Environment | Kaggle GPU / CUDA |

## 🔄 End-to-End Workflow

```mermaid
flowchart TD
    A[📚 Educational PDF Textbooks] --> B[Text Extraction]
    B --> C[Arabic Text Processing]
    C --> D[Text Chunking]
    D --> E[Embedding Generation]
    E --> F[FAISS Vector Index]
    D --> G[BM25 Index]

    H[Student Question] --> I[Query Embedding]
    I --> J[Hybrid Retrieval]
    F --> J
    G --> J

    J --> K[RRF Ranking]
    K --> L[Cross-Encoder Reranking]
    L --> M[Relevant Textbook Context]
    M --> N[Safety & Tutoring Logic]
    N --> O[Qwen3-4B LLM]
    O --> P[Educational Response 💬]
```

## 📊 Evaluation & Testing

The project includes evaluation and diagnostic components to assess different parts of the pipeline.

- 📌 PDF extraction diagnostics.
- 🔍 Retrieval quality checks.
- 🧪 Quick tutor evaluation using a separate test split.
- 🛡️ Safety and prompt-injection regression tests.
- ➗ Arithmetic and progressive-hint regression tests.
- 💾 Checkpoint-based experiment tracking and result persistence.

**Note:** Evaluation metrics should be reported only after running the complete evaluation on the prepared test dataset.

## ⚙️ Installation & Setup

### Requirements

- Python 3.10+
- NVIDIA GPU with CUDA support.
- Access to the educational PDF textbooks.
- Kaggle Notebook or a compatible GPU environment.

### Install Dependencies

```bash
pip install pymupdf pdfplumber sentence-transformers faiss-cpu rank-bm25 bitsandbytes accelerate "transformers>=4.51.0"
```

### Run the Project

1. Open the notebook in Kaggle.
2. Attach the educational PDF dataset.
3. Enable GPU acceleration (T4 recommended by the notebook).
4. Run the dependency installation and setup cells.
5. Execute the PDF extraction and knowledge-base building steps.
6. Run retrieval checks and tutor evaluation.
7. Test the tutor using the `ask_tutor()` function.

## 🚀 Future Improvements

- 📚 Expand the educational question bank, especially mathematics.
- 📈 Integrate MLflow for experiment tracking.
- 🧪 Compare different LLMs and embedding models.
- 🎯 Improve retrieval and answer-quality evaluation.
- 💻 Develop an interactive student-facing web application.
- 📊 Add more comprehensive evaluation metrics.

## ⚠️ Important Notes

- The system is an educational assistant, not a medical diagnostic tool.
- Responses depend on the quality and coverage of the provided textbooks.
- The project uses GPU acceleration for model inference and embedding generation.
- A complete evaluation report is required before claiming specific accuracy or performance results.

## 👩‍💻 Project Focus

**Artificial Intelligence | Large Language Models | Retrieval-Augmented Generation | NLP | Semantic Search | Intelligent Tutoring Systems**

---

⭐ If you find this project interesting, feel free to explore the implementation and follow its future development.
