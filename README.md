# 🏛️ Legal Research Assistant (GraphRAG + FastAPI)

This repository contains an AI-driven legal research assistant built using a hybrid **GraphRAG**, **vector retrieval**, and **LLM generation** workflow.  
The system is designed to help users explore legal cases, navigate statutes, and generate structured legal insights in a reliable and explainable way.

It reflects my interest in combining:
- Practical NLP applications  
- FastAPI-based backend engineering  
- Knowledge graph–augmented retrieval  
- Real-world GenAI/RAG architectures  

---

## ✨ Features

- **Context-Aware Legal Reasoning**  
  Generates grounded responses supported by retrieved case data.

- **Graph-Based Legal Exploration**  
  Uses Neo4j to build a connected view of legal entities such as cases, provisions, terms, and relationships.

- **Semantic Search & Retrieval**  
  Embeds legal text and retrieves relevant nodes/sections for evidence-backed answers.

- **Document Drafting Support**  
  Helps produce structured legal drafts such as notices, summaries, and explanations.

- **Dual LLM Support**  
  Works with Google Gemini, GROQ, or any other plugged-in LLM provider.

---

## ⚙️ Tech Stack

| Component | Technology |
|----------|------------|
| Backend | FastAPI |
| Frontend | Streamlit |
| Knowledge Graph | Neo4j |
| Retrieval | GraphRAG + Vector Search |
| LLMs | Google Gemini / GROQ |
| Embeddings & Pipelines | LangChain |

---

## 🔧 Setup Instructions

### **1. Prerequisites**
Make sure you have:
- Python 3.8+
- A running Neo4j instance  
- API keys for Google Gemini and/or GROQ

---

### **2. Clone the Repository**
```bash
git clone https://github.com/abdulrahim200/Legal-RAG.git
cd Legal-RAG
```
## 🔧 Installation & Setup

### **3. Install Dependencies**
```bash
pip install -r requirements.txt
```
### **4. Configure Environment Variables**

Set the following environment variables in your terminal, or place them inside a `.env` file:

```bash
export NEO4J_URI="neo4j_uri_here"
export NEO4J_USERNAME="neo4j_username_here"
export NEO4J_PASSWORD="neo4j_password_here"

export GROQ_API_KEY="your_groq_key"
export GEMINI_API_KEY="your_gemini_key"
```
### 🚀 Running the System
Start the FastAPI Backend
```bash
uvicorn backend:app --host 127.0.0.1 --port 9999
```
Start the Streamlit Frontend
```bash
streamlit run app.py
```
### 🌐 Access the Application

Once both backend and frontend are running, open:
```bash
http://localhost:8501
```

Enter any legal query (case law, statute lookup, or document drafting) and the assistant will generate responses backed by contextual evidence retrieved through the GraphRAG pipeline.
