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

CLI:
```bash
python pipeline.py
```

---

## 💼 Resume Line

Built a multi-agent AI system using LangChain that automates research workflows with search, scraping, writing, and critique agents.

---

## ⭐ Support

Give a ⭐ if you like this project!
