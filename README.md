# AI Knowledge Assistant

AI Knowledge Assistant is an AI-powered application that allows users to upload PDF documents and interact with them using natural language. The project uses Retrieval-Augmented Generation (RAG) to retrieve relevant document content and generate accurate responses using Large Language Models (LLMs).

This project is currently under active development and new features are being added regularly.

---

## Features

- Upload PDF documents
- Ask questions about uploaded documents
- Retrieval-Augmented Generation (RAG)
- LangChain Integration
- LangGraph Workflow
- AI-powered Question Answering
- Modern Web Interface

---

## Tech Stack

### Backend

- Python
- LangChain
- LangGraph
- OpenAI

### Frontend

- Next.js
- React
- Tailwind CSS

---

## Project Workflow

```text
                User
                  │
                  ▼
         Upload PDF Document
                  │
                  ▼
         Extract Document Text
                  │
                  ▼
         Generate Embeddings
                  │
                  ▼
          Vector Database
                  │
                  ▼
           Retrieve Context
                  │
                  ▼
             OpenAI LLM
                  │
                  ▼
            Generate Answer
                  │
                  ▼
               Response
```

---

## Planned Features

- Multiple document support
- Chat history
- User authentication
- FastAPI REST APIs
- PostgreSQL integration
- Docker support
- Cloud deployment
- Multi-Agent workflows using LangGraph

---

## Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/AI-Knowledge-Assistant.git
```

Install dependencies

```bash
yarn install
```

Run the frontend

```bash
cd frontend
yarn dev
```

Run the backend

```bash
cd backend
```

---

## Folder Structure

```text
AI-Knowledge-Assistant
│
├── backend/
├── frontend/
├── README.md
├── package.json
└── yarn.lock
```

---

## Future Scope

- Support multiple file formats
- Multi-agent AI workflows
- Real-time streaming responses
- Vector database optimization
- Docker deployment
- CI/CD pipeline
- Cloud deployment

---

## Author

Aditya Kumar Singh