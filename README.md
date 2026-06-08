# 🎓 Placement Dashboard & Recruitment Management Platform

A comprehensive full-stack placement management platform designed to streamline campus recruitment operations through centralized administration, intelligent analytics, automated workflows, and an AI-powered placement assistant.

The platform enables educational institutions to efficiently manage students, placement drives, recruiting companies, offers, notifications, analytics, and placement records from a single unified system.

---

# 👨‍💻 My Contributions

As a core contributor to this project, I was responsible for designing and implementing several critical components of the system, including:

### 🤖 AI Placement Chatbot (End-to-End Development)

* Designed and developed the complete AI chatbot architecture.
* Built the Retrieval-Augmented Generation (RAG) pipeline.
* Implemented document ingestion and processing workflows.
* Developed embedding generation and vector search mechanisms.
* Created context retrieval and response generation pipelines.
* Integrated Large Language Models (LLMs) for intelligent placement assistance.
* Built chatbot APIs and frontend-backend communication.
* Optimized retrieval accuracy and response quality.
* Implemented conversation management and query routing.

### 📊 Dashboard & Analytics Enhancements

* Improved placement analytics visualization.
* Enhanced reporting workflows.
* Optimized dashboard performance and data retrieval.
* Implemented additional statistical insights.

### 🔧 System Improvements

* Improved API structure and backend maintainability.
* Enhanced user experience across multiple modules.
* Contributed to feature integration and testing.
* Assisted in debugging, optimization, and deployment workflows.

---

# 📖 Overview

Managing campus placements often involves handling thousands of student records, company interactions, recruitment drives, and placement statistics.

This platform centralizes these processes into a single ecosystem that enables:

* Student profile management
* Recruitment drive administration
* Company management
* Offer approval workflows
* Placement analytics
* Notification systems
* AI-powered student assistance
* Administrative reporting

The platform is built using a modern React + FastAPI + MongoDB architecture and incorporates AI capabilities through Retrieval-Augmented Generation (RAG).

---

# 🚀 Core Features

## 🔐 Authentication & Security

* JWT-based Authentication
* Secure Password Hashing
* Role-Based Access Control (RBAC)
* Protected API Routes
* Session Management

---

## 👨‍🎓 Student Management

* Student profile creation
* Academic information management
* Placement status tracking
* Offer submission workflows
* Profile image uploads
* Placement history maintenance

---

## 🏢 Company Management

* Recruiter database management
* Company profile management
* Recruitment drive tracking
* Package and offer management
* Company hiring analytics

---

## 📅 Placement Drive Management

* Create and manage recruitment drives
* Configure eligibility criteria
* Monitor drive participation
* Track recruitment outcomes
* Maintain drive history

---

## 💼 Offer Management Workflow

### Student Features

* Submit placement offers
* Track approval status
* View placement records

### Administrative Features

* Review submitted offers
* Approve or reject offers
* Verify placement information
* Maintain placement statistics

### Workflow

Student Submission
→ Verification
→ Approval
→ Placement Record Update

---

## 📊 Analytics & Reporting

The platform provides detailed placement insights through interactive dashboards.

### Available Reports

* Student Reports
* Company Reports
* Branch Reports
* Batch Reports
* Placement Statistics
* Leaderboards

### Key Metrics

* Total Placements
* Placement Percentage
* Highest Packages
* Company-wise Hiring
* Branch Performance
* Batch Performance

---

## 🔔 Notification System

Real-time communication and updates for placement activities.

### Notification Types

* Placement Drive Announcements
* Offer Status Updates
* Administrative Notices
* Recruitment Alerts
* Student Updates

---

# 🤖 AI Placement Assistant

One of the primary highlights of the platform is the intelligent Placement Assistant.

The chatbot helps students by providing instant access to placement-related information and guidance.

### AI Features

* Placement FAQs
* Context-Aware Conversations
* Recruitment Information Retrieval
* Knowledge Base Search
* Intelligent Query Resolution
* Student Guidance Assistance

### AI Architecture

```text
User Query
    │
    ▼
Chat Interface
    │
    ▼
Query Analyzer
    │
    ▼
Retriever
    │
    ▼
Vector Database
    │
    ▼
Relevant Context
    │
    ▼
LLM Response Generator
    │
    ▼
Final Response
```

### AI Technologies

* Retrieval-Augmented Generation (RAG)
* Vector Embeddings
* Semantic Search
* Large Language Models (LLMs)
* Context Retrieval Systems

---

# 🏗️ System Architecture

```text
Frontend (React)
       │
       ▼
Backend (FastAPI)
       │
       ▼
MongoDB Database

Frontend
       │
       ▼
AI Chatbot Service
       │
       ▼
Retriever + Vector DB + LLM
```

---

# 🛠️ Technology Stack

## Frontend

* React.js
* Vite
* Tailwind CSS
* React Router
* Zustand
* Axios
* Recharts

## Backend

* FastAPI
* Python
* JWT Authentication
* bcrypt
* PyMongo

## Database

* MongoDB

## AI Stack

* Retrieval-Augmented Generation (RAG)
* Embedding Models
* Vector Search
* LLM Integration

---

# 📂 Project Structure

```text
Placement-Website/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── services/
│
├── backend/
│   ├── routes/
│   ├── authentication/
│   ├── models/
│   └── uploads/
│
├── AIChatBot/
│   ├── api/
│   ├── core/
│   ├── chatbot.py
│   ├── analyzer.py
│   └── vector_store/
│
└── README.md
```

---

# 🚀 Installation

## Frontend

```bash
cd frontend
npm install
npm run dev
```

## Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Environment Variables

```env
MONGO_URI=your_mongodb_uri
SECRET_KEY=your_secret_key
JWT_ALGORITHM=HS256
```

---

# 🎯 Future Enhancements

* AI Resume Analyzer
* Placement Prediction Models
* Mock Interview Generator
* Recruiter Portal
* Email Automation
* Mobile Application
* AI Career Guidance System

---

# 📄 License

This project was developed for educational and institutional placement management purposes.

---

# ⭐ Acknowledgements

Developed collaboratively to modernize and simplify placement management processes while integrating AI-powered assistance for students and administrators.
