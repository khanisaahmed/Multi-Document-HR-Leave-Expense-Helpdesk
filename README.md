Multi-Document HR Leave & Expense Helpdesk

A Retrieval-Augmented Generation (RAG) based application for answering employee queries related to HR leave policies and expense guidelines.

Project Author: Isa Ahmed Khan

Project Overview

The Multi-Document HR Leave & Expense Helpdesk is an AI-powered application that helps users find information from HR policy documents through natural language questions.

The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate context-based answers. It is designed to assist employees with queries about annual leave, sick leave, casual leave, leave eligibility, expense claims, reimbursement guidelines, and related HR policies.

Live Demo

"Click Here" (https://multi-document-hr-leave-expense-appdesk-9n3oix9nn5bmakij7zgsfl.streamlit.app/)

Project Objectives

- Simplify access to HR leave and expense policies.
- Allow users to ask questions in natural language.
- Retrieve relevant information from multiple documents.
- Generate answers based on the provided policy documents.
- Display source references to support generated answers.
- Support follow-up questions using conversation history.

Key Features

- Multi-Document Support: Upload PDF, TXT, and DOCX files.
- Document-Based Question Answering: Ask questions about uploaded HR documents.
- Hybrid Retrieval: Combines semantic search and keyword-based retrieval.
- Context-Aware Conversations: Supports follow-up questions using chat history.
- Source Citations: Displays relevant source documents for answers.
- Interactive Interface: Streamlit-based chat interface.
- Response Streaming: Displays generated responses in real time.

Sample Documents

The repository includes a sample HR policy document for testing the application.

Document: HR_Leave_and_Expense_Policy_Clean.pdf

Location: "documents/HR_Leave_and_Expense_Policy_Clean.pdf"

The sample document contains fictional HR policies covering:

- Annual leave entitlement and carry-forward rules.
- Sick leave entitlement and medical certificate requirements.
- Casual leave policies.
- Leave application and approval procedures.
- Business expense reimbursement guidelines.
- Expense claim documentation and approval requirements.
- Non-reimbursable expenses.

This document can be uploaded through the application to test document-based question answering.

How It Works

1. Upload HR policy documents.
2. Process and split documents into smaller text chunks.
3. Generate embeddings for document content.
4. Store document representations in a FAISS vector store.
5. Retrieve relevant information when a user asks a question.
6. Pass the retrieved context to the language model.
7. Generate an answer based on the available document information.
8. Display the answer along with relevant source references.

Technology Stack

- Python
- Streamlit
- LangChain
- Groq LLM
- HuggingFace Embeddings
- FAISS Vector Database
- BM25 Keyword Retrieval
- PyPDF
- Python-docx

Project Structure

Multi-Document-HR-Leave-Expense-Helpdesk/
│
├── documents/
│   └── HR_Leave_and_Expense_Policy_Clean.pdf
│
├── src/
│   ├── document_loader.py
│   ├── document_upload.py
│   ├── embeddings.py
│   ├── llm.py
│   ├── logging_config.py
│   ├── rag_chain.py
│   ├── retrieval.py
│   ├── utils.py
│   └── vector_store.py
│
├── app.py
├── config.py
├── main.py
├── requirements.txt
├── pyproject.toml
├── runtime.txt
└── README.md

Application Workflow

The application follows a RAG pipeline:

Document Ingestion → Text Splitting → Embedding Generation → Vector Storage → Relevant Document Retrieval → LLM Response Generation

Running the Application

Install the required dependencies:

pip install -r requirements.txt

Configure the required Groq API key using the application's environment configuration.

Start the Streamlit application:

streamlit run app.py

Expected Use Cases

- Checking annual and sick leave policies.
- Understanding casual leave eligibility.
- Finding leave application requirements.
- Checking expense claim submission guidelines.
- Understanding reimbursement requirements.
- Finding relevant information across multiple HR documents.

Project Scope and Limitations

This project focuses on document-based HR information retrieval and question answering. The responses depend on the content and accuracy of the uploaded documents.

It provides policy information and does not independently approve or reject leave requests or expense claims.

Author

Isa Ahmed Khan
