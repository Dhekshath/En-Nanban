# 🧠 En-Nanban – AI Powered Mental Health Support System

En-Nanban is a full-stack AI-powered mental health support platform designed to assist students through structured assessments, counselling sessions, and an intelligent RAG-based mental health assistant.

The system combines a scalable backend API with an AI Retrieval-Augmented Generation (RAG) engine to provide contextual mental health guidance based on verified psychological resources.

---

## 🚀 Features

### 👨‍🎓 Student Module
- Student registration & authentication
- Onboarding process
- Mental health questionnaire
- Session booking
- Query submission

### 👩‍⚕️ Counsellor Module
- Counsellor onboarding
- Session management
- Student interaction handling

### 🤖 AI RAG Engine
- PDF ingestion (WHO & mental health guides)
- Vector database using ChromaDB
- Context-aware AI response generation
- Retrieval-Augmented Generation architecture

### 🔐 Security
- Authentication middleware
- Role-based routing
- Secure API endpoints

### 🐳 DevOps Ready
- Docker support
- Docker Compose configuration
- Nginx reverse proxy setup

---

## 🛠 Tech Stack

### Backend
- Node.js
- Express.js
- PostgreSQL
- Docker
- Nginx

### AI Engine
- Python
- ChromaDB
- RAG Architecture
- PDF ingestion pipeline

---

## 📂 Project Structure
En-Nanban/
│
├── Mental-Health-Backend/
│ ├── controller/
│ ├── router/
│ ├── middleware/
│ ├── utils/
│ ├── tests/
│ ├── schema.sql
│ └── server.js
│
├── Mental-Health-RAG/
│ ├── src/
│ ├── data/
│ ├── main.py
│ └── requirements.txt
│
└── Docker & Compose configurations

---

## ⚙️ Installation & Setup

### 🔹 Backend Setup

```bash
cd Mental-Health-Backend
npm install
npm start

or using Docker:
docker-compose up --build

RAG Engine Setup:
cd Mental-Health-RAG
pip install -r requirements.txt
python main.py

🧠 How the RAG System Works

Mental health PDFs are ingested.

Text is embedded and stored in ChromaDB.

User queries are matched with relevant context.

AI generates contextual responses based on retrieved documents.

🎯 Use Case

This system is designed for:

Educational Institutions

Student Wellbeing Platforms

Mental Health Assistance Programs

AI-based Counselling Support Systems

🔮 Future Enhancements

Frontend web interface

Real-time chat integration

Emotion detection integration

Deployment on AWS / Azure

Mobile application integration

👤 Author

Dhekshath S

📜 License

This project is intended for academic and research purposes.
