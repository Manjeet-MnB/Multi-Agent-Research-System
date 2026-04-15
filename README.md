# 🧠 ResearchMind AI  
### Multi-Agent Research System

> Four specialized AI agents collaborate — searching, scraping, writing, and critiquing — to generate high-quality research reports on any topic.

---

## 🚀 Overview

ResearchMind AI is a multi-agent AI system that automates the complete research workflow using LangChain agents, LLMs, and web tools.

It performs:
- Web search
- Content scraping
- Report generation
- Output critique

All via a collaborative AI pipeline.

---

## 🧠 Architecture

User Input → Search Agent → Reader Agent → Writer → Critic → Final Report

---

## 🤖 Components

- Search Agent (Tavily)
- Reader Agent (BeautifulSoup scraping)
- Writer Chain (LLM report generation)
- Critic Chain (evaluation & scoring)

---

## 🛠️ Tech Stack

- Python
- LangChain
- OpenAI (gpt-4o-mini)
- Tavily API
- BeautifulSoup
- Streamlit

---

## ⚙️ Setup

```bash
git clone https://github.com/your-username/researchmind-ai.git
cd researchmind-ai
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create `.env` file:

```
OPENAI_API_KEY=your_key
TAVILY_API_KEY=your_key
```

---

## ▶️ Run

Streamlit UI:
```bash
streamlit run app.py
```

Screenshots:

![1](https://github.com/user-attachments/assets/568569bf-6707-446f-9bc0-1e502df101b4)
![2](https://github.com/user-attachments/assets/40c3ddcf-4db6-404e-a457-65a0f682dfb2)
![3](https://github.com/user-attachments/assets/284bea1d-a44e-4f32-80a5-45371d5f319b)
![4](https://github.com/user-attachments/assets/dd67d777-ab55-413b-80f7-f375ff285c11)
![6](https://github.com/user-attachments/assets/8c70eaff-87a4-4b42-be96-5952f417813f)


## ⭐ Support

Give a ⭐ if you like this project!
