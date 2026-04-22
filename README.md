🚀 Agentic RAG Pipeline (Production-Grade System)

A scalable and intelligent Agentic Retrieval-Augmented Generation (RAG) system designed to perform advanced querying over local documents using multi-agent collaboration, vector databases, and LLM-driven reasoning.

This project evolves from a simple RAG setup into a production-ready backend service with monitoring, containerization, and CI/CD integration.

📌 Core Features
🔍 Querying over local documents (PDFs / text files)
🧠 Low-latency LLM inference powered by Groq
🧩 Multi-agent architecture using CrewAI
⚡ REST API built with FastAPI
📊 Experiment tracking via MLflow
🐳 Fully Dockerized backend
🔁 CI/CD pipeline using GitHub Actions
🧪 Includes both Basic RAG and Agentic RAG implementations
🧱 System Architecture
User Query
   ↓
FastAPI Endpoint (/ask)
   ↓
CrewAI Agents
   ├── Researcher → Retrieves relevant context (ChromaDB)
   ├── Writer → Generates structured response
   └── Editor → Verifies accuracy & prevents hallucination
   ↓
Final grounded response
📂 Project Layout
WEEK11/
│
├── agentic_rag/              # Production Agentic RAG (Dockerized)
│   ├── api/
│   ├── agents/
│   ├── crew/
│   ├── ingestion/
│   ├── services/
│   ├── vectorstore/
│   ├── mlflow_utils/
│   ├── schemas/
│   ├── tools/
│   ├── data/
│   ├── mlruns/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── RAG/                      # Basic RAG Pipeline
│   ├── pipeline.py
│   ├── embedding.py
│   ├── data_loader.py
│   ├── rag_search.py
│   ├── data/
│   └── vectorstore/
│
├── .github/workflows/
├── .env
└── .gitignore
🧠 Task 1: Basic RAG Pipeline

Located in: RAG/

🔹 Overview
Loads documents from local directory
Splits text into chunks:
Chunk size: 500
Overlap: 50
Generates embeddings using open-source models
Stores vectors in ChromaDB
Retrieves relevant chunks and answers queries
▶️ Run Basic Pipeline
cd RAG
python pipeline.py
⚙️ Workflow
Load → Clean → Split → Embed → Store → Retrieve → Answer
⚠️ Limitations
Single-step retrieval only
No validation mechanism
Can hallucinate if context is insufficient
🤖 Task 2: Agentic RAG (Advanced System)

Located in: agentic_rag/

🔹 Enhancements over Basic RAG
Capability	Basic RAG	Agentic RAG
Retrieval	✅	✅
Multi-agent reasoning	❌	✅
Hallucination control	❌	✅
Confidence validation	❌	✅
Structured output	❌	✅
🧠 Multi-Agent Design (CrewAI)
👨‍🔬 Researcher
Fetches relevant information from vector database
✍️ Writer
Generates a well-structured response
🧪 Editor
Ensures:
No hallucinated content
Only retrieved facts are used

Fallback response:

"I don't know based on the provided documents."
⚡ Task 3: API & Monitoring
🔹 FastAPI Endpoint
POST /ask
Request
{
  "query": "What is AI?"
}
Response
{
  "query": "...",
  "answer": "...",
  "latency": 3.41,
  "model_used": "groq/llama-3.3-70b-versatile"
}
📊 MLflow Tracking

Tracks:

Latency
Prompts
Model usage

Run dashboard:

mlflow ui
🐳 Docker Setup
📍 Build Image
cd agentic_rag
docker build -t agentic-rag:0.0.1 .
▶️ Run Container
docker run -d -p 8000:8000 \
-e GROQ_API_KEY=your_api_key \
--name agentic-rag-container \
agentic-rag:0.0.1
🔁 CI/CD Pipeline

Located at:

.github/workflows/docker-build.yml
✔ On Every Push
Builds Docker image
Verifies successful build
🔐 Environment Variables
GROQ_API_KEY=your_api_key
🚀 Run Locally
cd agentic_rag
pip install -r requirements.txt
uvicorn api.main:app --reload
🧪 Data Ingestion
python main.py

(Select ingestion mode from CLI)

⚠️ Additional Notes
Uses Groq API instead of Ollama
.dockerignore excludes:
mlruns/
vectorstore/
data/
These components are generated dynamically at runtime
🎯 Key Highlights
✅ Dual architecture (Basic + Agentic RAG)
✅ Multi-agent reasoning with validation
✅ Reduced hallucination risk
✅ Production-ready API service
✅ CI/CD enabled
✅ MLflow-based monitoring
👨‍💻 Author

Ankit Kumar Gupta
GitHub: https://github.com/AKcs2310/rag_pipeline
