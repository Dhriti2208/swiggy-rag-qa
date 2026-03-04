# Swiggy Annual Report RAG QA System

This project implements a Retrieval-Augmented Generation (RAG) based question answering system that can answer questions from the Swiggy Annual Report FY 2023–24.

The system retrieves relevant sections from the document and generates accurate answers using an LLM.

---

## Dataset / Document

- **Document Name:** Swiggy Annual Report FY 2023–24  
- **Format:** PDF  
- **Source:** Publicly available Swiggy Annual Report 


---

## Technologies Used

- Python
- LangChain
- FAISS Vector Database
- HuggingFace Embeddings (BAAI/bge-small-en-v1.5)
- Groq LLM API

---

## System Architecture

1. Load Annual Report PDF
2. Split document into chunks
3. Generate embeddings
4. Store embeddings in FAISS vector database
5. Retrieve relevant chunks using semantic search
6. Generate answer using LLM

---

## Features

- Retrieval-Augmented Generation (RAG)
- Financial data extraction layer
- Governance data extraction layer
- Hybrid retrieval (vector search + reranking)
- CLI based Question Answering interface
- Evaluation using gold dataset

---

## Example Questions

- What was the total consolidated income for FY24?
- What was the net loss after tax for FY24?
- How many board meetings were held during FY24?
- When was Lynks Logistics Limited acquired?

---

## How to Run

1. Install required libraries
2. Upload Swiggy Annual Report PDF
3. Run the notebook
4. Ask questions using the CLI interface

Example:

Ask a question (type 'exit' to stop)

---

## Author

Dhriti Jain
