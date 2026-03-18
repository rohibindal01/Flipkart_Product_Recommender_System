# 🛒 Flipkart RAG Chatbot System

## 📌 Project Overview

This project is a **Retrieval-Augmented Generation (RAG) based chatbot** built using Flask.  
It allows users to ask questions (e.g., about products or data), retrieves relevant information from a vector store, and generates intelligent responses using an LLM.

The system also includes **monitoring using Prometheus** to track API usage.

---

## 🔄 Basic Flow of the Project

1. **Application Startup**
   - Flask app initializes using `create_app()`
   - Environment variables are loaded using `.env`

2. **Data Ingestion**
   - `DataIngestor` loads and processes data
   - Data is converted into embeddings
   - Stored in a vector database

3. **RAG Chain Setup**
   - `RAGChainBuilder` creates a retrieval + generation pipeline
   - Connects vector store with LLM

4. **User Interaction**
   - User opens UI (`/`)
   - Sends query via form (`/get` endpoint)

5. **Query Processing**
   - Query is passed to RAG chain
   - Relevant data is retrieved
   - LLM generates final answer

6. **Response Delivery**
   - Answer is returned to user

7. **Monitoring**
   - `/metrics` endpoint exposes Prometheus metrics

---

## 🛠️ Technologies Used

### 👨‍💻 Backend
- Python
- Flask

### 🧠 AI / ML
- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)

### 📦 Data Processing
- Custom Data Ingestion Pipeline
- Vector Store (Embeddings-based retrieval)

### 📊 Monitoring
- Prometheus (`prometheus_client`)

### ⚙️ Utilities
- dotenv (environment variable management)

---

## 🏗️ Project Architecture

```
User (Web UI)
      |
      v
Flask Application
  |        |         |
  v        v         v
 "/"     "/get"   "/metrics"
  |        |         |
  |        |         +--> Prometheus Metrics
  |        |
  |        +--> User Query
  |               |
  |               v
  |        RAG Chain (RAGChainBuilder)
  |               |
  |       -----------------------
  |       |                     |
  |       v                     v
  |  Vector Store           LLM
  |  (Retriever)      (Answer Generator)
  |       |
  |       v
  |  Embedded Data
  |       |
  |       v
  |  Data Ingestion
  |  (DataIngestor)
  |       |
  |       v
  |   Source Data
  |
  +--> Final Response to User
```

---

## 📄 Detailed Project Information

### 🔧 Core Components

#### 1. Flask Application
- Handles routing and user interaction
- Endpoints:
  - `/` → UI page
  - `/get` → chatbot response
  - `/metrics` → monitoring

#### 2. DataIngestor
- Loads and processes data
- Converts data into embeddings
- Stores in vector database

#### 3. RAGChainBuilder
- Builds the RAG pipeline
- Connects retriever + LLM
- Executes queries using `.invoke()`

#### 4. Prometheus Monitoring
- Tracks total HTTP requests
- Helps in system observability

---

## 🚀 How It Works (Simple)

1. Load and embed data  
2. Store embeddings in vector database  
3. User asks a question  
4. System retrieves relevant data  
5. LLM generates answer  
6. Answer is returned to user
