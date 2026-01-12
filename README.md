# 🤖 Multi-Agent AI Travel Planning System using LLMs

An end-to-end **Generative AI-powered travel planning system** that leverages **Large Language Models (LLMs)**, **multi-agent reasoning**, and **prompt orchestration** to automatically generate personalized travel plans based on user preferences.

This project demonstrates **real-world GenAI system design** using **CrewAI and LangChain**, integrated with an interactive **Streamlit UI**.

---

## 🚀 Project Overview

Planning a trip involves multiple decision layers — destination selection, research, itinerary planning, and budget optimization.
This project simulates that workflow using **AI agents**, each responsible for a specialized task, collaboratively producing a complete travel plan.

The system supports:

* Personalized destination recommendations
* Detailed city research
* Day-wise itinerary generation
* Budget-aware travel planning

---

## 🧠 System Architecture

The project is implemented in **two parallel AI orchestration approaches**:

### 1️⃣ CrewAI-based Multi-Agent Architecture

* Each task is handled by a **dedicated AI agent**
* Agents collaborate through a centralized **Crew**
* Mimics real-world team-based problem solving

### 2️⃣ LangChain-based Prompt Orchestration

* Uses **PromptTemplates + RunnableSequence**
* Executes tasks sequentially using a shared LLM
* Lightweight and modular alternative to agent-based systems

Both approaches are exposed through a **common Streamlit frontend** for comparison.

---

## 🧩 AI Agents & Responsibilities

| Agent                    | Responsibility                                           |
| ------------------------ | -------------------------------------------------------- |
| City Selection Expert    | Recommends cities based on preferences & visa rules      |
| Local Destination Expert | Provides cultural insights, attractions & transport tips |
| Travel Planner           | Creates detailed day-by-day itineraries                  |
| Budget Specialist        | Generates budget breakdown aligned with user limits      |

---

## 🖥️ User Interface

* Built using **Streamlit**
* Collects real-time user preferences:

  * Travel type
  * Interests
  * Season
  * Duration
  * Budget
  * Visa requirement
* Displays AI-generated outputs in structured, readable sections

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **LLMs:** LLaMA-3.1 (via Groq API)
* **GenAI Frameworks:** CrewAI, LangChain
* **Frontend:** Streamlit
* **Concepts:**

  * Multi-Agent Systems
  * Prompt Engineering
  * LLM Orchestration
  * Generative AI Pipelines

---

## 📂 Project Structure

```
AI-Agent/
│
├── main.py                # Streamlit app (CrewAI version)
├── main_langchain.py      # Streamlit app (LangChain version)
├── travel.py              # CrewAI agents, tasks, crew orchestration
├── travel_langchain.py    # LangChain prompt-based orchestration
├── .env                   # API keys (not committed)
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run Locally

1. **Clone the repository**

```bash
git clone https://github.com/shivavadtyavath/AI-Agent.git
cd AI-Agent
```

2. **Install dependencies**

```bash
pip install -r requirements.txt
```

3. **Set environment variables**

```bash
GROQ_API_KEY=your_api_key_here
```

4. **Run the application**

```bash
streamlit run main.py
# or
streamlit run main_langchain.py
```

---

## 🎯 Key Highlights

* Designed an **end-to-end GenAI system**, not just API calls
* Demonstrates **multi-agent collaboration using LLMs**
* Compares **CrewAI vs LangChain** orchestration strategies
* Built with **production-style modular architecture**
---

## 📌 Use Cases

* Personalized travel planning
* GenAI system design demonstration
* Multi-agent LLM research & comparison

