🏨 RAG-Based AI Hotel Assistant

Final Year Project (FYP)

"Python" (https://img.shields.io/badge/Python-3.x-blue?logo=python)
"FastAPI" (https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)
"AI" (https://img.shields.io/badge/Artificial%20Intelligence-AI-orange)
"RAG" (https://img.shields.io/badge/Architecture-RAG-purple)
"Status" (https://img.shields.io/badge/Status-In%20Development-yellow)

---

📖 Project Overview

An intelligent, RAG-based AI chatbot designed for hotel reservation and recommendation. The system understands natural language queries, retrieves relevant hotel information, checks live room availability, and provides personalized recommendations based on user preferences.

The chatbot integrates with the partner's hotel management platform using a hybrid integration approach involving REST APIs, Appwrite SDK, and Webhooks.

🚀 Key Features

- 🤖 AI-powered conversational assistant
- 🏨 Intelligent hotel search and recommendations
- 📅 Live room availability checking
- 💰 Budget-based hotel filtering
- 👥 Guest capacity verification
- ⭐ Hotel comparison and ranking
- 🛎️ Facilities and policy information
- 📚 RAG-based question answering
- 💬 Multi-turn conversation management
- 📊 Authorized administrator analytics

🛠️ Technology Stack

Technology| Purpose
Python| Core programming language
FastAPI| AI backend service
Qwen LLM| Natural language processing
Hugging Face| Model integration
RAG| Knowledge retrieval
Appwrite| Database integration
REST API| System communication
Webhooks| Knowledge synchronization
Next.js| Partner application integration
Git & GitHub| Version control

🏗️ System Architecture

flowchart TD
    A[Next.js Hotel Website] --> B[FastAPI AI Assistant]
    B --> C[Qwen LLM]
    B --> D[RAG Pipeline]
    B --> E[Recommendation Engine]
    B <--> F[Appwrite Database]
    F -->|Webhooks| D

🧠 AI Workflow

1. User submits a natural language query.
2. AI extracts user requirements.
3. Relevant hotel data is retrieved.
4. Recommendation engine filters and ranks results.
5. RAG retrieves relevant descriptive information.
6. Qwen generates a contextual response.

📂 Project Scope

This repository focuses on:

- AI chatbot backend
- RAG pipeline
- Hotel recommendation engine
- Conversation management
- Hybrid Appwrite integration
- API development and testing

The hotel management website and core reservation system are developed by the project partner.

📄 Documentation

- Software Requirements Specification (SRS)
- Software Design Document (SDD)
- Final Year Project Proposal
- System Architecture
- API Documentation

🎓 Academic Information

University: The Islamia University of Bahawalpur

Student: Noman Saeed

Project Type: Final Year Project (FYP)

Domain: Artificial Intelligence & Natural Language Processing

Supervisor: Dr. Omer Riaz

---

<p align="center">
  <b>Developed by Noman Saeed</b>
  <br>
  <i>Building Intelligent AI Solutions</i>
</p>
