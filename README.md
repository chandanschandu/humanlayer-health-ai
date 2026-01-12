# HumanLayer Health AI

## A Unified AI Avatar–Driven Multimodal Patient Intelligence Engine for Preventive & Predictive Care

**Team:** HumanLayer Health AI  
**Hackathon Project:** Transforming fragmented, reactive healthcare into continuous, predictive, and patient-centric care.

---

## 🎯 Project Overview

This project presents a single, integrated AI healthcare platform designed to transform fragmented, reactive, and time-consuming patient assessment workflows into a continuous, predictive, and patient-centric care experience.

The system combines voice-first AI avatars, modular AI agents, passive multimodal sensing, explainable medical intelligence, persistent patient memory, and real-time risk scoring to improve healthcare delivery, patient engagement, and early risk detection—especially in India's resource-constrained environments.

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/your-username/humanlayer-health-ai.git
cd humanlayer-health-ai

# Install dependencies
pip install -r requirements.txt

# Run the application
python main.py
```

---

## 🏗️ System Architecture

```
User / Patient
   ↓
Voice-enabled AI Avatar
   ↓
AI Agents (Python-based)
   ↓
Patient Medical Memory (Digital Health Twin)
   ↓
Risk Scoring & Explainable Insights
   ↓
Doctor-ready Summary / Patient Guidance
```

---

## 🔧 Technology Stack

- **Backend:** Python, FastAPI
- **AI:** LLMs (Groq / OpenAI), LangChain
- **ML & Signals:** Librosa, OpenCV, MediaPipe
- **Voice:** Whisper, Coqui TTS / Web Speech API
- **Database:** MongoDB / SQLite
- **Deployment:** Render, Railway, Vercel

---

## 📁 Project Structure

```
humanlayer-health-ai/
├── README.md
├── requirements.txt
├── main.py
├── src/
│   ├── agents/
│   │   ├── intake_agent.py
│   │   ├── symptom_agent.py
│   │   ├── mental_health_agent.py
│   │   ├── summary_agent.py
│   │   └── risk_scoring_agent.py
│   ├── avatar/
│   │   ├── voice_interface.py
│   │   ├── tts_engine.py
│   │   └── avatar_ui.py
│   ├── sensors/
│   │   ├── voice_analysis.py
│   │   ├── facial_analysis.py
│   │   └── behavioral_signals.py
│   ├── memory/
│   │   ├── patient_profile.py
│   │   ├── digital_twin.py
│   │   └── medical_memory.py
│   ├── reports/
│   │   ├── lab_parser.py
│   │   ├── imaging_parser.py
│   │   └── explainable_ai.py
│   └── utils/
│       ├── config.py
│       ├── database.py
│       └── helpers.py
├── tests/
├── docs/
└── deployment/
```

---

## 🔄 End-to-End Workflow

### 1. Patient Entry & AI Mode Activation
- User opens the platform and activates AI Mode
- AI avatar initiates calm, empathetic conversation

### 2. Voice-Based Pre-Assessment Interview
- Structured conversational intake covering demographics, symptoms, medical history, lifestyle, and mental well-being

### 3. Modular AI Agent Processing
- **Intake Agent** – Controls interview flow
- **Symptom Analysis Agent** – Extracts and categorizes symptoms
- **Mental Health Agent** – Detects stress, anxiety, emotional cues
- **Summary Agent** – Generates clinical summaries
- **Risk Scoring Agent** – Computes triage priority

### 4. Passive Multimodal Signal Detection
- Voice patterns (pitch, pauses, energy)
- Facial cues (blink rate, eye openness)
- Behavioral signals (response delays, repetition)
- Historical trends

### 5. Medical Report & Imaging Upload
- Parse lab reports and medical summaries
- Extract key values and flag abnormalities
- AI-powered explanations (no diagnosis)

### 6. Explainable AI via Voice Avatar
- Explains findings in simple language
- Answers patient questions naturally
- Clarifies medical terminology

### 7. Digital Health Twin (MVP)
- Persistent patient health profile
- Symptoms history, emotional patterns, risk scores
- Uploaded reports and interaction summaries

### 8. Context-Aware Medical Memory
- Remembers past complaints, stress triggers, emotional trends
- Enables personalized follow-ups and smarter conversations

### 9. Risk Scoring & Triage
- Combines physical symptoms, mental health indicators, passive signals, and longitudinal history
- Output: Low Risk, Medium Risk, High Priority

### 10. Doctor-Ready Summary
- Concise clinician-facing summary
- Chief complaint, symptom timeline, mental health indicators, risk level, report insights

---

## 🛡️ Ethics, Safety & Compliance

- ✅ No medical diagnosis or prescriptions
- ✅ AI supports clinicians, does not replace them
- ✅ Explainable outputs
- ✅ Patient data privacy respected
- ✅ Works without GPU (CPU-only deployment)

---

## 📈 Impact & Benefits

### For Patients
- Improved understanding of health conditions
- Emotional support and empathetic interaction
- Early risk awareness and prevention
- Voice-first accessibility for low literacy users

### For Doctors
- Reduced workload through structured pre-assessment
- Faster decision-making with organized data
- Better patient preparation before consultations

### For Healthcare System
- Scalable and cost-effective solution
- Preventive-first approach to healthcare
- Deployable in rural and resource-constrained settings

---

## 🇮🇳 Relevance to India

- **GPU-Free Operation:** Works on low-cost devices
- **Voice-Based Interface:** Overcomes literacy barriers
- **Rural Deployment:** Suitable for clinics with limited infrastructure
- **Mental Health Support:** Addresses stigma through empathetic AI
- **Affordable Solution:** Cost-effective digital healthcare

---

## 🔮 Future Vision

This project enables a shift from isolated clinical visits to a continuous, predictive, and emotionally intelligent healthcare journey—empowering patients, supporting doctors, and strengthening India's digital health ecosystem
