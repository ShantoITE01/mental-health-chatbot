# 🌿 Mental Health Chatbot
### Culturally Safe Support for Aboriginal & Torres Strait Islander Youth

  
Supervisor: Dr. Cat Kutay

---

## 🔗 Live Demo
👉 [Click here to try the chatbot](https://shantoite01.github.io/mental-health-chatbot/)

---

## 📌 About
A culturally safe mental health chatbot grounded in the **AIMhi Stay Strong framework** — designed specifically for Aboriginal and Torres Strait Islander youth in Australia.

- ✅ 4-step Stay Strong flow: Strengths → Worries → Goals → Actions  
- 🚨 Crisis detection with immediate helpline display (13YARN, Lifeline, Kids Helpline)  
- 🔒 No data stored — fully private and offline-capable  
- 🤖 Full system: FastAPI + Llama 3.2 + RAG  

---

## 🌿 AIMhi Stay Strong Framework

| Step | Question | Purpose |
|------|----------|---------|
| 1. Strengths | "What is going well in your life?" | Build confidence & trust |
| 2. Worries | "What is causing you stress?" | Identify the problems |
| 3. Goals | "What do you want in your life?" | Set a direction |
| 4. Actions | "One small step you can take today?" | Take real action |

---

## ⚙️ System Architecture

```
User Message
     ↓
Crisis Detection (keyword check)
     ↓ (if safe)
Flow Manager (Stay Strong steps)
     ↓
RAG — searches AIMhi knowledge base
     ↓
Llama 3.2 (local AI — fully offline)
     ↓
Response to User
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, JavaScript |
| Backend | FastAPI (Python) |
| AI Model | Llama 3.2 — runs locally, no internet needed |
| RAG | AIMhi knowledge base retrieval |
| Crisis Detection | Keyword monitoring → helplines |
| Privacy | No login, no data stored, no cloud |

---

## 🚨 Crisis Detection

If a user types crisis-related keywords, the chatbot immediately shows:

- 📞 **13YARN** — 13 92 76
- 📞 **Lifeline** — 13 11 14  
- 📞 **Kids Helpline** — 1800 55 1800

---

## 🔒 Privacy & Ethics

- No user login required
- No chat logs saved
- Runs fully offline
- Respects Indigenous Data Sovereignty
- Follows National Digital Mental Health Standards

---



---

---

## 🔮 My Future Research Plans


### 1. 🧠 Fine-tuning LLMs on Indigenous Language Patterns
Train a small language model specifically on Indigenous English, community stories, and AIMhi-approved content — reducing cultural bias in AI responses and improving relevance for Aboriginal and Torres Strait Islander users.

**Why it matters:** Current LLMs are trained on Western-dominant data. Fine-tuning on Indigenous corpora will make conversational AI genuinely culturally safe.

### 2. 📊 Conversational Visualisation Dashboard
Build an NLP-powered dashboard where health workers can visualise anonymised, aggregated trends from chatbot sessions — e.g. most common worries, goal completion rates, crisis frequency.

**Connection to Dr. Rafiqul Islam's research:** This directly aligns with his work on *Natural Language to Visualization* and *Explainable Conversational Visualizations* at CDU.

### 3. 🌏 Multilingual & Multimodal Support
Extend the chatbot to support Indigenous languages (e.g. Kriol, Yolŋu Matha) using speech-to-text and text-to-speech — making it accessible to users with low literacy.

### 4. 🔍 RAG Optimisation for Low-Resource Cultural Domains
Improve the Retrieval Augmented Generation (RAG) pipeline for low-resource cultural knowledge bases — evaluating embedding models for cultural relevance, not just semantic similarity.

### 5. 🏥 Clinical Integration & Evaluation
Pilot the chatbot with Aboriginal Medical Services — measuring real-world wellbeing outcomes, help-seeking behaviour, and cultural resonance through longitudinal study.

---

> *"This project showed me that AI can be both technically rigorous and deeply human. My goal is to continue building AI systems that serve communities that mainstream technology has overlooked."*



## 📚 References

- Nagel, T., & Dingwall, K. M. (2014). AIMhi Stay Strong planning. Menzies School of Health Research.
- Povey, J., et al. (2020). Drafting the AIMhi-Y app. Internet Interventions, 21, 100318.
- Zhao, S., et al. (2024). Retrieval Augmented Generation and beyond. arXiv:2409.14924.

---

> — Hasibul Hasan Shanto, CDU Master of IT
>

*Charles Darwin University — Faculty of Science and Technology — 2025*
