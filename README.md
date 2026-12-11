Multi-Document HR Leave & Expense Helpdesk

An AI-powered Retrieval-Augmented Generation (RAG) application for answering employee questions about HR leave policies and expense reimbursement guidelines.

Project Author: Isa Ahmed Khan

1. Project Overview

The Multi-Document HR Leave & Expense Helpdesk is an AI-powered document question-answering application designed to help employees find information from HR policy documents.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate context-based responses.

It focuses on employee queries related to annual leave, sick leave, casual leave, leave approval procedures, and expense reimbursement policies.

2. Selected Project Topic

Track: RAG

Topic: Multi-Document HR Leave & Expense Helpdesk

Orchestration Pattern: Conversational History-Aware RAG

The application supports context-aware follow-up questions using conversation history and document retrieval.

3. Live Demo

"Click Here to Open the HR Helpdesk Application" (https://multi-document-hr-leave-expense-appdesk-9n3oix9nn5bmakij7zgsfl.streamlit.app/)

4. Project Objectives

- Simplify access to HR leave and expense policies.
- Allow employees to ask questions in natural language.
- Retrieve information from uploaded HR documents.
- Generate answers grounded in document content.
- Provide relevant source references.
- Support follow-up questions through conversation history.

5. Key Features

- Multi-Document Upload: Supports PDF, TXT, and DOCX files.
- Document-Based Question Answering: Answers questions using uploaded documents.
- Hybrid Retrieval: Combines semantic search and keyword-based retrieval.
- Context-Aware Conversations: Supports follow-up questions using chat history.
- Source Citations: Displays relevant document references.
- Interactive Interface: Built using Streamlit.
- Response Streaming: Displays generated responses in real time.

6. Sample Documents

The repository includes a sample HR policy document:

File: "HR_Leave_and_Expense_Policy_Clean.pdf"

Location: "documents/HR_Leave_and_Expense_Policy_Clean.pdf"

The fictional sample policy covers:

- Annual leave entitlement and carry-forward rules.
- Sick leave entitlement and medical certificates.
- Casual leave.
- Leave application and approval procedures.
- Business expense reimbursement.
- Expense claim deadlines and documentation.
- Non-reimbursable expenses.

This document is provided as sample input for testing the HR Helpdesk application.

7. Technology Stack

- Python
- Streamlit
- LangChain
- Groq LLM
- HuggingFace Embeddings
- FAISS Vector Database
- BM25 Keyword Retrieval
- PyPDF
- Python-docx

8. Project Structure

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
├── .env.example
└── README.md

9. How the Application Works

1. The user uploads HR policy documents.
2. The application extracts text from the documents.
3. The extracted text is divided into smaller chunks.
4. Embeddings are generated for the document chunks.
5. Document representations are stored in a FAISS vector store.
6. Relevant information is retrieved using semantic and keyword-based retrieval.
7. The retrieved context is passed to the language model.
8. The application generates an answer and displays relevant source references.

Workflow:

Document Upload → Text Extraction → Text Splitting → Embedding Generation → Vector Storage → Information Retrieval → Answer Generation

10. Running the Application Locally

Step 1: Clone the repository

git clone https://github.com/khanisaahmed/Multi-Document-HR-Leave-Expense-Helpdesk.git

Step 2: Open the project directory

cd Multi-Document-HR-Leave-Expense-Helpdesk

Step 3: Install dependencies

pip install -r requirements.txt

Step 4: Configure the API key

Configure your Groq API key using the application's environment configuration.

Do not upload private API keys to GitHub.

Step 5: Start the application

streamlit run app.py

11. Testing the Application

Upload the sample HR policy PDF through the Streamlit interface and create document embeddings.

Example test questions:

- How many annual leave days are employees entitled to?
- How many annual leave days can be carried forward?
- When do carried-forward leaves expire?
- How many sick leave days are provided?
- When can a medical certificate be requested?
- What is the deadline for expense reimbursement claims?
- Are traffic fines reimbursable?

The application should retrieve answers from the uploaded policy document.

12. Project Scope and Limitations

The application focuses on document-based HR information retrieval and question answering.

The accuracy of responses depends on the content and quality of the uploaded documents.

The application provides policy information and does not independently approve or reject leave requests or expense claims.

Implementation note: The current application uses Groq and HuggingFace embeddings. Ollama-based local inference, Langfuse observability, and automated Langfuse Dataset evaluation are not included in the current implementation.

13. Author

Isa Ahmed Khan
