# MCQ Agent — AI-Powered Quiz Generator

An AI-powered web application that transforms learning materials into multiple-choice questions (MCQs). Upload a document, optionally focus on a topic, generate a quiz or exam, submit answers, review explanations, and export an answer-key PDF.

**Live application:** https://mcq-agent.vercel.app  
**Backend API:** https://mcq-agent-8e4n.onrender.com  
**API health check:** https://mcq-agent-8e4n.onrender.com/health

## Features

- **Document uploads:** Accepts PDF, DOCX, PPTX, and TXT files (up to 40 MB).
- **Automatic question generation:** Extracts text, splits it into chunks, and generates structured MCQs from the uploaded material.
- **Topic-focused generation:** Enter a topic to retrieve relevant chunks using Gemini embeddings and Pinecone vector search before generating questions.
- **Quiz mode:** Correct answers are withheld until submission. After submitting, users receive a score, percentage, question-level feedback, and study recommendations.
- **Exam mode:** Generates an exam-style set of questions and answer data for review/export.
- **PDF export:** Creates an answer-key PDF for completed quizzes and exam-mode question sets.
- **Temporary vector storage:** Topic-focused uploads use session-specific Pinecone namespaces. A scheduled cleanup removes expired namespaces (configured with a two-hour TTL).

## Application architecture

```text
                   React + Vite frontend
                            |
                      FastAPI REST API
                            |
                  Document upload & parsing
                            |
                   Text chunking (LangChain)
                            |
                 +----------+-----------+
                 |                      |
          General generation      Topic-focused flow
                 |                      |
          Document chunks        Gemini embeddings
                 |                      |
                 |                Pinecone vector DB
                 |                      |
                 +----------+-----------+
                            |
                    Relevant text context
                            |
                 Groq-hosted language model
                            |
                 Structured MCQ generation
                            |
                     Quiz / Exam flow
                            |
                 Grading & study insights
                            |
                       PDF export
```

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, React Router, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Document processing | LangChain document loaders, PyPDF, Docx2txt, Unstructured |
| Text splitting | LangChain RecursiveCharacterTextSplitter |
| Embeddings | Google Gemini Embeddings (`models/gemini-embedding-001`) |
| Vector database | Pinecone |
| LLM | Groq — `openai/gpt-oss-120b` |
| PDF generation | ReportLab |
| Scheduled cleanup | APScheduler |

## How it works

1. Upload a supported document and choose the number of questions and generation mode.
2. The backend extracts the document text and splits it into smaller chunks.
3. In general mode, chunks are passed as context for question generation.
4. In topic-focused mode, chunks are embedded and stored in a session-specific Pinecone namespace. A retriever selects relevant chunks for the requested topic.
5. The Groq-hosted model generates structured MCQs with four options, a correct answer, and an explanation.
6. In quiz mode, answers are withheld from the initial response. When the user submits, the backend grades responses and generates study recommendations.
7. Users can download a PDF answer key after submitting a quiz, or export the exam-mode questions.

## Run locally

### Prerequisites

- Python version specified in `Agent/.python-version`
- Node.js and npm
- API keys for Google AI, Groq, and Pinecone

### 1. Clone the repository

```bash
git clone https://github.com/Anshilahir1620/MCQ_Agent.git
cd MCQ_Agent
```

### 2. Configure the backend

```bash
cd Agent
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create an `.env` file inside the `Agent` directory:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Start the API from the `Agent` directory:

```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`. Interactive API documentation is available at `http://localhost:8000/docs`.

### 3. Configure the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will print the local frontend URL in the terminal.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API service status |
| GET | `/health` | Health check |
| POST | `/api/generate` | Upload a document and generate MCQs |
| POST | `/api/quiz/{session_id}/submit` | Submit quiz answers and receive grading/insights |
| GET | `/api/quiz/{session_id}/result` | Retrieve a submitted quiz result |
| GET | `/api/quiz/{session_id}/download-pdf` | Download the completed quiz answer key |
| POST | `/api/export-pdf` | Export exam-mode questions as a PDF |

The portfolio assistant is also mounted under `/portfolio`.

## Environment variables

| Variable | Used for |
|---|---|
| `GOOGLE_API_KEY` | Gemini embeddings for topic-focused retrieval |
| `GROQ_API_KEY` | LLM-based MCQ and study-insight generation |
| `PINECONE_API_KEY` | Vector index and namespace operations |
| `GEMINI_API_KEY` | Portfolio assistant's Gemini API client |
| `GEMINI_MODEL` | Optional model override for the portfolio assistant (defaults to `gemini-2.5-flash`) |

Keep API keys in environment variables. Never commit real credentials or production `.env` files.

## Repository structure

```text
MCQ_Agent/
├── Agent/
│   ├── api/
│   │   └── routes.py
│   ├── Files/
│   ├── assistant.py
│   ├── index.py
│   ├── main.py
│   └── requirements.txt
└── frontend/
    ├── public/
    ├── src/
    ├── package.json
    └── vite.config.js
```

## Notes and limitations

- File upload currently enforces a 40 MB limit and supports PDF, DOCX, PPTX, and TXT through the API route.
- The topic-focused retrieval path creates temporary Pinecone namespaces and relies on the configured cleanup scheduler.
- Quiz sessions are stored in the backend process memory; restarting the backend or using multiple independent instances can affect session availability.
- External AI and vector database services require valid API keys and may enforce their own quotas and rate limits.
- The portfolio assistant uses a separate Gemini API key and a knowledge file configured in the deployment environment.
- The portfolio assistant currently loads its knowledge file from the absolute path `/etc/secrets/knowledge.json` during backend startup. A local run must provide that file at the configured path or update the path handling in `Agent/assistant.py`.

## Author

**Anshil Chotara**  
GitHub: [@Anshilahir1620](https://github.com/Anshilahir1620)

---

Built as a practical project to explore document processing, retrieval-augmented generation (RAG), LLM-powered structured output, and full-stack AI application development.
