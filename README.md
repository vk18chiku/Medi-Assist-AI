---
title: MediAssist AI
emoji: 🏥
colorFrom: blue
colorTo: indigo
sdk: docker
pinned: false
---

# 🩺 MediAssist AI - Your Smart Healthcare Companion

![MediAssist AI Banner](https://img.shields.io/badge/MediAssist-AI%20Healthcare-blue?style=for-the-badge&logo=health)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111.0-green?logo=fastapi)
![Streamlit](https://img.shields.io/badge/Streamlit-1.39.0-red?logo=streamlit)

MediAssist AI is an advanced, AI-powered healthcare companion designed to bridge the gap between patients and medical information. Powered by a **Multi-Agent AI System**, it offers highly accurate symptom checking, doctor recommendations, intelligent report analysis, and a seamless appointment booking system.

---

## 🌟 Live Demo

**Experience MediAssist AI live on Hugging Face Spaces:**  
👉 **[Click Here for the Live Demo](https://huggingface.co/spaces/Uttam1695/MediAssist-AI-2)**

---

## ✨ Key Features

### 🤖 Smart Multi-Agent Architecture
Our system uses a central **Supervisor Agent** that intelligently routes your queries to specialized AI agents:
*   **🩺 Symptom Agent:** Describe your symptoms, and it will explain possible causes and **automatically recommend the exact specialist** you need to see.
*   **📅 Appointment Agent:** Seamlessly book, view, and manage appointments with doctors directly through the chat.
*   **💊 Medicine & RAG Agent:** Provides reliable medical information, over-the-counter medicine advice, and general health guidelines.
*   **📄 OCR & Vision Agent:** Upload medical reports (Images or Scanned PDFs) and get an instant, easy-to-understand summary. It uses **OpenAI Vision** to extract text even from embedded images in scanned PDFs!

### 💬 Premium Chat Interface
*   A sleek, modern chat interface tailored for optimal user experience.
*   Maintains a dynamic, persistent chat history so you can save, resume, or delete your past health consultations anytime.

### 🔐 Secure Authentication & Role Management
*   **OTP-based Email Verification** for safe and secure registration and login.
*   Two distinct portals: **Patient View** and **Doctor View**.

### 👨‍⚕️ Doctor Directory & Dashboard
*   **For Patients:** Find specialists, view doctor profiles (with avatars, experience, and ratings), and book appointments efficiently.
*   **For Doctors:** A dedicated dashboard to view patient requests, accept/reject appointments, and manage their schedule.

---

## 🛠️ Technology Stack

*   **Frontend:** Streamlit (Customized CSS & JS for a premium UI)
*   **Backend:** FastAPI, Python, SQLAlchemy, JWT Authentication
*   **AI & LLMs:** LangChain, LangGraph, OpenAI (GPT-4o-mini & GPT-3.5-turbo)
*   **Database:** SQLite (Relational DB for users, doctors, chats, and appointments)
*   **Infrastructure:** Docker & Docker Compose for rapid, containerized deployment

---

## 🚀 Getting Started

### Prerequisites
*   [Python 3.10+](https://www.python.org/downloads/) (For local development)

### Environment Variables
Create a `.env` file in the root directory and add your API keys:
```env
OPENAI_API_KEY=your_openai_api_key
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

### Run Locally
1. **Start the Backend:**
    ```bash
    pip install -r requirements.txt
    uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
    ```
2. **Start the Frontend:**
    ```bash
    cd frontend/streamlit
    streamlit run app.py
    ```

---

## 🤝 Contributing
Contributions are always welcome! Feel free to open an issue or submit a Pull Request if you have suggestions for improvements.

## 📜 License
This project is licensed under the MIT License.
