# SevaStack – Design Document

## 1. System Overview

SevaStack is an AI-powered public opportunity access system built using a Retrieval-Augmented Generation (RAG) architecture.

The system acts as a reasoning layer between citizens and government scheme documents.

---

## 2. High-Level Architecture

User Interface (Web App)
        ↓
Backend API (FastAPI / Flask)
        ↓
User Profile Processor
        ↓
Vector Database (FAISS / ChromaDB)
        ↓
LLM via AWS Bedrock
        ↓
Response Generator with Source Attribution

---

## 3. Core Components

### 3.1 Frontend
- Web-based chat interface
- Profile input form
- Results display with eligibility reasoning

### 3.2 Backend
- API handling
- Prompt engineering
- Response formatting

### 3.3 Vector Database
- Stores embeddings of scheme documents
- Enables similarity-based retrieval

### 3.4 AI Model (LLM)
- Performs reasoning and explanation
- Generates simplified summaries
- Ensures contextual eligibility analysis

---

## 4. AI Workflow

1. User submits query and profile details.
2. Query is embedded and matched against stored scheme documents.
3. Top relevant documents are retrieved.
4. LLM receives:
   - User profile
   - Retrieved document context
   - Structured prompt
5. LLM generates:
   - Eligibility explanation
   - Personalized recommendation
   - Application guidance
   - Source references

---

## 5. Responsible AI Design

- Retrieval grounding to reduce hallucination
- Source display for transparency
- Clear disclaimers
- No automated decision-making authority
- User data not permanently stored

---

## 6. Scalability Design

- AWS Bedrock for model scalability
- Amazon S3 for document storage
- Lambda for scalable backend processing
- Modular architecture for expansion

---

## 7. Security Considerations

- Minimal user data storage
- Encrypted API communication (HTTPS)
- No sensitive identity information required

---

## 8. Future Enhancements

- Voice-based interface (AWS Polly)
- Real-time translation (AWS Translate)
- Mobile-first deployment
- Integration with official APIs
