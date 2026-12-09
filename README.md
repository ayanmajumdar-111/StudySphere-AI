# StudySphere AI
### RAG-Based Student Learning and Course Management System

StudySphere AI is an AI-powered academic learning assistant that uses **Retrieval-Augmented Generation (RAG)** to help students learn from their own lecture materials.

The application allows students to upload PDF lecture notes, ask questions based on the uploaded content, generate examination papers, create MCQs, and take interactive quizzes with automatic scoring.

Developed as part of the **The Data Alchemists (TDA) AI Project**.

## Live Demo

**Try StudySphere AI here:**  
https://studysphere---ai.streamlit.app/

Explore the AI-powered study assistant, upload your lecture PDFs, ask questions, generate MCQs and create practice question papers.

---

## Features

### 1. PDF Upload and Processing
- Upload multiple lecture PDFs.
- Extract text automatically using PyMuPDF.
- Divide extracted text into smaller overlapping chunks.
- Generate embeddings and store them in ChromaDB.

### 2. RAG-Based AI Chatbot
- Ask questions based on uploaded study materials.
- Retrieve relevant information using semantic similarity.
- Generate answers using Google Gemini.
- View retrieved source passages.

### 3. Exam-Oriented Answer Generation
- Choose between normal explanations and 2, 3, 5, or 10-mark answers.
- Generate appropriately structured, examination-oriented responses.

### 4. MCQ Generator
- Generate 5, 10, 15, or 20 MCQs.
- Select Easy, Medium, or Hard difficulty.
- Receive answer keys with explanations.
- Download generated questions.

### 5. Question Paper Generator
- Generate Mid-Semester and End-Semester examination papers.
- Select 30, 50, or 100 total marks.
- Customize difficulty.
- Generate marking schemes and download papers.

### 6. Interactive Quiz
- Generate an interactive multiple-choice quiz.
- Attempt questions and submit answers.
- Receive automatic scores and percentages.
- Review correct answers and explanations.

### 7. Gemini API Reliability
- Automatic retries for temporary server errors.
- Fallback model support.
- Basic error handling for API failures.

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| PDF Processing | PyMuPDF |
| Vector Database | ChromaDB |
| Embedding Model | ChromaDB Default Embeddings |
| Generative AI | Google Gemini API |
| LLM SDK | Google GenAI Python SDK |

---

## RAG Architecture

The project follows a Retrieval-Augmented Generation pipeline.

**Document processing:**

1. A student uploads lecture PDFs.
2. PyMuPDF extracts the document text.
3. The text is divided into overlapping chunks.
4. ChromaDB generates embeddings and stores the chunks.

**Question answering:**

1. The student enters a question.
2. ChromaDB retrieves the most relevant chunks.
3. The retrieved information and question are sent to Gemini.
4. Gemini generates an answer grounded in the retrieved material.
5. The application displays the answer and supporting source passages.

```text
              PDF Upload
                   |
             Text Extraction
                   |
              Text Chunking
                   |
           Embedding Generation
                   |
             ChromaDB Storage
                   |
Student Question -> Similarity Search
                   |
           Relevant Text Chunks
                   |
               Gemini LLM
                   |
           AI-Generated Answer
```

---

## Installation and Setup

### Prerequisites

- Python 3.11 or a compatible Python version
- Internet connection
- Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/ayanmajumdar-111/StudySphere-AI.git
cd StudySphere-AI
```

Replace the placeholder values with your repository information.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

On Windows, activate it with:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure the Gemini API key

Create `.streamlit/secrets.toml` using the provided `secrets.toml.example` as a reference.

```toml
GEMINI_API_KEY = "YOUR_API_KEY"
```

Never commit your actual API key to GitHub.

### 5. Run the application

```bash
python -m streamlit run app.py
```

Open the local address displayed in the terminal, usually:

`http://localhost:8501`

---

## How to Use

1. Launch the Streamlit application.
2. Upload one or more lecture PDFs.
3. Click **Process Documents**.
4. Ask questions through the AI chatbot.
5. Select an exam-oriented answer format if required.
6. Generate MCQs or examination papers.
7. Take an interactive quiz and review your score.

---

## Limitations

- Primarily supports text-based PDFs; scanned documents may require OCR.
- RAG retrieval uses selected text chunks rather than the entire document.
- MCQs and question papers may not cover every topic in a large syllabus.
- AI-generated answers and answer keys should be verified for accuracy.
- Internet connectivity and an available Gemini API quota are required.
- The local ChromaDB knowledge base is not designed for separate user accounts.

---

## Future Improvements

- PPTX and DOCX document support.
- Advanced topic-wise retrieval.
- Personalized learning recommendations.
- Previous-year question paper analysis.
- User authentication and separate document collections.
- Improved source citations with document names and page numbers.
- Cloud deployment.

---

## Project Objective

The objective of StudySphere AI is to combine document retrieval and generative AI into an accessible academic learning platform that simplifies studying, examination preparation, and self-assessment.
