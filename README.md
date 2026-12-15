# Intelligent Document Assistant — RAG AI Agent V2.0

A learning-focused, no-code Retrieval-Augmented Generation (RAG) chatbot built with n8n, Google Gemini, Supabase and PostgreSQL. Upload a PDF directly in chat and ask questions about its contents.

## Features
- Direct PDF upload and upload confirmation
- PDF text extraction, chunking and vector embeddings
- Semantic retrieval and document-based answers
- Automatic replacement of previous document vectors
- Session-based PostgreSQL chat memory
- Handling of unrelated questions in the demonstrated test

## Architecture
![n8n workflow](images/workflow.jpg)

- Upload: Chat Trigger → IF → Extract from File → Supabase Vector Store → SQL cleanup → Edit Fields
- Questions: Chat Trigger → IF → AI Agent → Supabase retrieval + Gemini → response
- Memory: AI Agent ↔ PostgreSQL Chat Memory

## Demonstration
![PDF upload](images/upload.jpg)
![Document Q&A](images/chat.jpg)

The local prototype was tested with a Golf Rules PDF. The replacement test returned one new document ID with 69 chunks, as reported during testing. An unrelated Sudoku question was rejected.

**Live deployment:** Not publicly hosted. n8n runs locally; Gemini and Supabase are cloud services. A recorded demo link can be added here after recording.

## Documentation
[Project documentation (PDF)](RAG_Project_Documentation_V2.0.pdf)

## Local setup
1. Install and start n8n locally.
2. Create a Supabase project with pgvector, a `documents` table (id, content, metadata, embedding), and a compatible `match_documents` similarity-search function. Match the vector dimension to the embedding model.
3. Configure Google Gemini, Supabase and PostgreSQL credentials in n8n. Configure PostgreSQL chat memory.
4. Import the exported V2.0 workflow JSON (add your sanitized backup to this repository).
5. Verify table names, credentials and model settings, then publish the workflow and open its local chat URL.
6. Upload a PDF in chat and ask a question.

## Limitations
This is a portfolio prototype, not a production service. Separate form upload compatibility, automatic memory reset, source citations, concurrent upload safety, failure recovery and backup restoration are not verified or are deferred. Never commit API keys, passwords, private documents or chat histories.

## Skills demonstrated
RAG, embeddings, vector search, prompt-based document Q&A, SQL, PostgreSQL, n8n workflow automation and debugging.
