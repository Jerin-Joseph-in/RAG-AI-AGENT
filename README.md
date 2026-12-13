# Intelligent Document Assistant — RAG AI Agent

An AI-powered document question-answering system built using Retrieval-Augmented Generation (RAG), n8n, Google Gemini and Supabase.

## Project Overview

The Intelligent Document Assistant allows users to upload PDF documents and interact with their content through a conversational AI chatbot.

The system retrieves relevant information from a vector database before generating context-aware responses.

## Live Demo

[Launch Intelligent Document Assistant](https://rag-ai-agent.app.n8n.cloud/webhook/eec0b459-b6b2-46ab-862b-4b2b5601b9ad/chat)

Experience the AI-powered RAG Document Assistant
without any login or registration.

### Access Control

- Public Chat: Accessible to everyone.
- Document Upload: Restricted to authenticated admin.
- Document Retrieval: Powered by Supabase Vector Store.
- AI Responses: Powered by Google Gemini.
## Key Features

- Automated PDF ingestion and text extraction
- Document chunking and vector embeddings
- Semantic similarity search
- Retrieval-Augmented Generation (RAG)
- AI-powered document question answering
- Persistent conversational memory
- Password-protected hosted chatbot
- Database and workflow backup

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI response generation |
| Gemini Embeddings | Text vectorization |
| Supabase | Vector database |
| pgvector | Semantic similarity search |
| PostgreSQL | Conversational memory |
| GitHub | Version control |

## System Architecture

```mermaid
flowchart TD
    A[PDF Upload] --> B[Text Extraction]
    B --> C[Document Chunking]
    C --> D[Gemini Embeddings]
    D --> E[Supabase Vector Store]
    F[User Question] --> G[AI Agent]
    G <--> E
    G <--> H[Google Gemini]
    G <--> I[PostgreSQL Chat Memory]
    G --> J[Context-Aware Response]
```

## How It Works

### 1. Document Ingestion

PDF documents are uploaded, processed, divided into chunks and converted into vector embeddings.

### 2. Knowledge Retrieval

Relevant document chunks are retrieved from Supabase based on semantic similarity to the user's question.

### 3. AI Response Generation

Google Gemini uses the retrieved information to generate context-aware answers.

### 4. Conversational Memory

PostgreSQL stores conversation history, allowing the chatbot to maintain context across multiple messages.

## Security

- Basic authentication for hosted chat
- Secure credential management
- SSL-enabled database connection
- Separate private database backups

## Testing

- PDF ingestion: Passed
- Document retrieval: Passed
- AI response generation: Passed
- Conversational memory: Passed
- Hosted chatbot: Passed

## Current Status

Version 1.1 — Functional prototype.

Database restore verification and permanent hosting are pending.

## Future Enhancements

- Multiple document management
- Source citations
- Custom chatbot interface
- Improved document chunking
- Permanent self-hosted deployment
- Advanced user authentication

## Author

Jerin Joseph

Built as a practical exploration of AI agents, workflow automation, vector databases and Retrieval-Augmented Generation.
