---
title: MediAssist AI
emoji: 🏥
colorFrom: blue
colorTo: indigo
sdk: docker
pinned: false
---

<div align="center">
  <img src="https://img.shields.io/badge/MediAssist-AI%20Healthcare-blue?style=for-the-badge&logo=health" alt="MediAssist AI Banner">
  
  <h1>🩺 MediAssist AI</h1>
  <p><em>An intelligent healthcare assistant that streamlines symptom analysis and patient triage using machine learning.</em></p>

  <!-- Badges -->
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python" alt="Python Version"></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-0.111.0-green?logo=fastapi" alt="FastAPI"></a>
  <a href="https://streamlit.io/"><img src="https://img.shields.io/badge/Streamlit-1.39.0-red?logo=streamlit" alt="Streamlit"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Build-Passing-brightgreen" alt="Build Status">
</div>

---

## 📖 About the Project

In today's fast-paced world, timely access to preliminary healthcare information is crucial. **MediAssist AI** bridges the gap between patients and medical insights by acting as a smart healthcare companion. Powered by a robust Multi-Agent AI System, the application allows users to describe their symptoms, receive accurate AI-driven analysis, get specialist recommendations, and seamlessly book appointments. It empowers users with actionable medical intelligence while maintaining a highly secure and intuitive environment.

> **Live Demo:** Experience the application live on [Hugging Face Spaces](https://huggingface.co/spaces/Uttam1695/MediAssist-AI-2).

---

## ✨ Key Features

- **🧠 Real-time Symptom Analysis:** Leverage intelligent agents to describe symptoms and instantly receive possible causes and exact specialist recommendations.
- **📄 AI-Powered Report Summarization:** Upload medical reports (Images/PDFs) and extract actionable text using advanced Vision and OCR models.
- **📅 Seamless Appointment Management:** End-to-end booking system for patients and a dedicated management dashboard for doctors.
- **🔐 Secure Data Handling:** OTP-based email verification, Role-Based Access Control (Patient vs. Doctor), and JWT authentication.
- **⚡ Rapid API Responses:** High-performance backend driven by FastAPI ensuring fast and reliable data fetching.
- **🎨 Intuitive UI:** Premium, modern chat interface built with Streamlit, maintaining persistent chat histories for better context tracking.

---

## 🏗️ Architecture & Workflow

MediAssist AI employs a **Multi-Agent Architecture** orchestrated by a central Supervisor Agent:

1. **User Input:** A patient interacts with the Streamlit chat interface, asking a health-related question or uploading a report.
2. **Supervisor Routing:** The central agent analyzes the intent and routes the query to the most capable specialized agent:
   - *Symptom Agent* for health diagnoses.
   - *Appointment Agent* for scheduling.
   - *Medicine/RAG Agent* for drug info and health guidelines.
   - *OCR/Vision Agent* for processing uploaded medical documents.
3. **Processing & Retrieval:** The chosen agent processes the request (utilizing LLMs, LangChain, or OCR), queries the SQLite database if necessary, and formats the response.
4. **Output Delivery:** The result is delivered back to the user rapidly via the FastAPI backend to the frontend UI.

---

## 🛠️ Tech Stack

- **Frontend:** [Streamlit](https://streamlit.io/) (enhanced with custom CSS/JS)
- **Backend:** [FastAPI](https://fastapi.tiangolo.com/), Python
- **AI & Machine Learning:** LangChain, LangGraph, OpenAI (GPT-4o-mini & GPT-3.5-turbo), Vision AI
- **Database:** SQLite, SQLAlchemy
- **Security:** JWT Authentication, OTP-based verification
- **Deployment:** Docker, Docker Compose

---

## 🚀 Getting Started

Follow these instructions to set up the project locally on your machine.

### Prerequisites

Ensure you have the following installed:
- **Python 3.9+**
- **pip** (Python package installer)
- **Git**

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/MediAssist-AI.git
   cd MediAssist-AI
   ```

2. **Set up environment variables:**
   Create a `.env` file in the root directory and add your credentials:
   ```env
   OPENAI_API_KEY=your_openai_api_key
   SMTP_EMAIL=your_email@gmail.com
   SMTP_PASSWORD=your_app_password
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

To run the application locally, you need to start both the backend API and the frontend UI.

**Step 1: Start the Backend (FastAPI)**
Open a terminal in the root directory and run:
```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```
*The backend API will be available at `http://localhost:8000`*

**Step 2: Start the Frontend (Streamlit)**
Open a new terminal window/tab, navigate to the frontend directory, and run:
```bash
cd frontend/streamlit
streamlit run app.py
```
*The web interface will automatically open in your default browser at `http://localhost:8501`*

### Usage

Once the app is running:
1. **Register/Login** using your email (OTP verification).
2. Choose your role (**Patient** or **Doctor**).
3. **Patient:** Start chatting with the AI, describe symptoms, upload reports, or search for a doctor to book an appointment.
4. **Doctor:** Navigate to your dashboard to review and manage patient appointment requests.

---

## 🔮 Future Scope & Roadmap

- **Database Migration:** Transition from SQLite to PostgreSQL/MySQL for higher concurrency and scalability in a production environment.
- **EHR Integration:** Integrate with Electronic Health Records (EHR) systems to securely pull and push patient medical histories.
- **Mobile Application:** Develop a cross-platform mobile app (e.g., React Native/Flutter) for increased accessibility and push notifications.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

## 📬 Contact

- **Project Developer** - [Your Name / Link to LinkedIn]
- **Project Link** - [https://github.com/yourusername/MediAssist-AI](https://github.com/yourusername/MediAssist-AI)

<p align="center">
  <i>Developed with ❤️ for smarter healthcare.</i>
</p>
