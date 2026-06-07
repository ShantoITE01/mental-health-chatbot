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

## 📚 References

- Nagel, T., & Dingwall, K. M. (2014). AIMhi Stay Strong planning. Menzies School of Health Research.
- Povey, J., et al. (2020). Drafting the AIMhi-Y app. Internet Interventions, 21, 100318.
- Zhao, S., et al. (2024). Retrieval Augmented Generation and beyond. arXiv:2409.14924.

---

*Charles Darwin University — Faculty of Science and Technology — 2025*
