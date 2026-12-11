Multi-Document HR Leave & Expense Helpdesk

AI-Powered Document Question Answering System Using Retrieval-Augmented Generation (RAG)

Project Author: Isa Ahmed Khan
Project Track: RAG
Selected Topic: Multi-Document HR Leave & Expense Helpdesk

---

1. Project Overview

The Multi-Document HR Leave & Expense Helpdesk is an AI-powered application that helps employees retrieve information from HR policy documents through natural language questions.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate context-based responses.

It focuses on employee queries related to leave entitlements, leave application procedures, sick leave, and expense reimbursement policies.

2. Project Objectives

- Provide easy access to HR policy information.
- Enable employees to ask questions in natural language.
- Retrieve relevant information from multiple uploaded documents.
- Generate answers grounded in document content.
- Support conversational follow-up questions.
- Display relevant source references for answers.

3. Live Application

Streamlit Web Application: "Click Here to Open the HR Helpdesk" (PASTE_YOUR_EXISTING_STREAMLIT_URL_HERE)

4. Selected Topic and Orchestration

Component| Details
Track| RAG
Project Topic| Multi-Document HR Leave & Expense Helpdesk
Orchestration Pattern| Conversational History-Aware RAG
Language| Python
User Interface| Streamlit
LLM Provider| Groq

The selected topic focuses on answering multi-turn employee questions while using conversational history to understand follow-up queries.

5. Key Features

- Multi-Document Upload: Supports PDF, TXT, and DOCX documents.
- Document Processing: Extracts and processes text from uploaded files.
- Semantic Retrieval: Retrieves relevant document content using embeddings.
- Hybrid Retrieval: Combines semantic search and BM25 keyword retrieval.
- Conversational Context: Uses chat history to support follow-up questions.
- Source References: Displays relevant document sources.
- Interactive Interface: Provides a Streamlit-based chat interface.
- Response Streaming: Displays generated responses progressively.

6. Sample HR Documents

The repository includes a sample HR policy document for testing the application.

Sample Document: "HR_Leave_and_Expense_Policy_Clean.pdf"

Repository Location:

"documents/HR_Leave_and_Expense_Policy_Clean.pdf"

The sample document is a fictional company policy created for academic testing. It covers:

Policy Area| Information Covered
Annual Leave| Annual leave entitlement and carry-forward rules
Sick Leave| Sick leave entitlement and medical certificates
Casual Leave| Casual leave entitlement
Leave Approval| Application and approval procedures
Expense Reimbursement| Claim submission and approval requirements
Non-Reimbursable Expenses| Personal expenses and traffic fines

Users can upload this document through the application to test document-based question answering.

7. Technology Stack

Technology| Purpose
Python| Core programming language
Streamlit| Web application interface
LangChain| RAG workflow and orchestration
Groq| Language model inference
HuggingFace Embeddings| Text embedding generation
FAISS| Vector storage and similarity search
BM25| Keyword-based retrieval
PyPDF| PDF text extraction
python-docx| DOCX document processing

8. Project Architecture and Workflow

The application follows a document-based RAG workflow:

1. Document Upload: Users upload HR policy documents.
2. Text Extraction: Text is extracted from the uploaded documents.
3. Text Chunking: Extracted text is divided into smaller chunks.
4. Embedding Generation: Embeddings are generated for document chunks.
5. Vector Storage: Document embeddings are stored in FAISS.
6. Information Retrieval: Relevant content is retrieved using semantic and keyword-based search.
7. Context Processing: Retrieved information and conversation history are used to prepare the query context.
8. Answer Generation: The language model generates a response based on the retrieved information.
9. Source Display: Relevant document references are presented with the response.

9. Repository Structure

Multi-Document-HR-Leave-Expense-Helpdesk/
│
├── documents/
│   └── HR_Leave_and_Expense_Policy_Clean.pdf
│
├── src/
│   └── Application source modules
│
├── app.py
├── config.py
├── main.py
├── requirements.txt
├── pyproject.toml
├── runtime.txt
├── .python-version
├── .env.example
├── .gitignore
└── README.md

10. Installation and Setup

Prerequisites

- Python 3.13
- Git
- Groq API Key

Step 1: Clone the Repository

git clone https://github.com/khanisaahmed/Multi-Document-HR-Leave-Expense-Helpdesk.git

Step 2: Navigate to the Project Directory

cd Multi-Document-HR-Leave-Expense-Helpdesk

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Configure the API Key

Configure your Groq API key using the application's environment configuration.

Never upload private API keys or credentials to GitHub.

Step 5: Run the Application

streamlit run app.py

The application will open in your browser.

11. Sample Test Queries

After uploading the sample HR policy document and creating document embeddings, users can test the application with questions such as:

- How many annual leave days are employees entitled to?
- How many unused annual leave days can be carried forward?
- When do carried-forward leave days expire?
- How many sick leave days are available?
- When can a medical certificate be requested?
- What is the deadline for submitting expense claims?
- What documents are required for expense reimbursement?
- Are personal expenses reimbursable?

Follow-up questions can also be asked to test conversational context retention.

12. Scope and Limitations

The application is designed for document-based HR information retrieval and question answering.

- Responses depend on the information available in uploaded documents.
- The application does not independently approve or reject leave requests.
- The application does not independently approve or process expense reimbursements.
- Information not covered by the uploaded documents may not be available to the chatbot.

Implementation status: The current application uses Groq-based inference and HuggingFace embeddings. Langfuse observability and automated Langfuse Dataset evaluation are separate project requirements and are not claimed as implemented in this version.

13. Author

Isa Ahmed Khan

Multi-Document HR Leave & Expense Helpdesk
Academic RAG Project
