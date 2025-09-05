# 🤖 AI Workflows with n8n

This repository contains end-to-end **AI workflows built using n8n**, leveraging **OpenAI, Pinecone, Google Drive, Gmail, Tavily, and Google Sheets** to automate real-world tasks.

## ⚡ Implemented Workflows

### 1. RAG Pipeline & Chatbot
**Retrieval-Augmented Generation (RAG)** chatbot using:
- **Google Drive** → Upload & manage documents  
- **Pinecone** → Vector database for embeddings  
- **OpenAI Embeddings** → `text-embedding-3-small`  
- **n8n AI Agent** → Chat interface connected to Pinecone  

**Flow:**  
Google Drive → Pinecone Indexing → OpenAI Embeddings → Chatbot  
---

### 2. Automated Customer Support
An AI-powered workflow that replies to support emails automatically:
- **Trigger:** Gmail incoming email  
- **Classifier:** OpenAI text classifier to route support queries  
- **Knowledge Base:** Pinecone (FAQs, policies)  
- **Responder:** AI Agent + OpenAI chat model  
- **Output:** Automated reply via Gmail  

**Flow:**  
Gmail Trigger → Classify → Pinecone Query → AI Response → Gmail Reply  

---

### 3. LinkedIn Content Creation & Scheduling
Automated LinkedIn content generation using:
- **Google Sheets** → Topics database  
- **Tavily Search API** → Fetch relevant insights  
- **OpenAI Agent** → Generate LinkedIn-ready posts  
- **Sheets Update** → Store generated content for scheduling  

**Flow:**  
Sheets Trigger → Tavily Search → AI Post Generation → Sheets Update  

---

## 🎯 Bonus Workflows (Optional Extensions)
- **Invoice Automation**: Extract fields from invoices in Google Drive → Store in Sheets → Draft email with AI → Send via Gmail.  
- **Image Generation for LinkedIn Posts**: Generate post + AI-generated image → Send via Gmail.  
- **Multi-Agent System**: Orchestrator agent routing tasks to specialized agents (content, email, calendar, contacts).  

---

## 🛠️ Tech Stack

- [n8n](https://n8n.io/) – Workflow automation  
- [OpenAI](https://platform.openai.com/) – Chat & Embedding models  
- [Pinecone](https://www.pinecone.io/) – Vector DB for semantic search  
- [Tavily](https://tavily.com/) – AI-first web search API  
- Google Cloud APIs – Drive, Sheets, Gmail  
- Supabase/Postgres – Optional backend for structured storage  

---
