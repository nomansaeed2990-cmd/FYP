<div align="center">

# 🏨 RAG-Based AI Hotel Assistant

### Final Year Project (FYP)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![AI](https://img.shields.io/badge/Artificial%20Intelligence-AI-orange)
![RAG](https://img.shields.io/badge/Architecture-RAG-purple)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

**Intelligent Hotel Search, Reservation & Recommendation**

</div>

---

## 📖 Project Overview

An intelligent RAG-based AI chatbot designed for hotel reservation
and recommendation. The assistant will understand natural language
queries, retrieve hotel information, check live room availability,
and recommend hotels based on user preferences.

The chatbot will integrate with the partner's Next.js and Appwrite
hotel management platform through REST APIs, the Appwrite Python SDK,
and webhooks.

## 🚀 Key Features

- 🤖 AI-powered conversational assistant
- 🏨 Intelligent hotel search and recommendations
- 📅 Live room availability checking
- 💰 Budget-based hotel filtering
- 👥 Guest capacity verification
- ⭐ Hotel comparison and ranking
- 🛎️ Facilities and policy information
- 📚 RAG-based question answering
- 💬 Multi-turn conversation management
- 📊 Authorized administrator analytics (planned)

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | AI backend service |
| Qwen LLM | Natural language processing |
| Hugging Face | Model integration |
| RAG | Knowledge retrieval |
| Appwrite | Database integration |
| REST API | System communication |
| Webhooks | Knowledge synchronization |
| Next.js | Partner application integration |
| Git & GitHub | Version control |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Next.js Hotel Website] <-->|REST API| B[FastAPI AI Assistant]
    B <--> C[Qwen LLM]
    B <--> D[RAG Pipeline]
    B <--> E[Recommendation Engine]
    B <-->|Python SDK / REST API| F[Appwrite]
    F -->|Webhooks| B
```

## 🧠 AI Workflow

1. The user submits a natural language query.
2. Qwen identifies the user's requirements.
3. The assistant retrieves relevant live hotel data.
4. The recommendation engine filters and ranks hotels.
5. RAG retrieves relevant descriptions, FAQs, and policies.
6. Qwen generates a response using the retrieved information.

## 📂 Project Scope

This repository focuses on:

- AI chatbot backend
- RAG pipeline
- Hotel recommendation engine
- Conversation management
- Hybrid Appwrite integration
- API development and testing

The partner develops the hotel management website, core database,
and reservation workflow.

## 📄 Documentation

- Software Requirements Specification (SRS)
- Software Design Document (SDD)
- Final Year Project Proposal

## 🎓 Academic Information

| Field | Details |
|---|---|
| University | The Islamia University of Bahawalpur |
| Student | Noman Saeed |
| Project Type | Final Year Project (FYP) |
| Domain | Artificial Intelligence & NLP |
| Supervisor | Dr. Omer Riaz |

---

<div align="center">

**Developed by Noman Saeed**

*Building Intelligent AI Solutions*

</div>
