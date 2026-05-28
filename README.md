````md id="5v8h2r"
# ResearchGPT AI – Multi-Agent Research Assistant

ResearchGPT AI is an advanced multi-agent Generative AI research assistant capable of autonomously searching, extracting, analyzing, and generating structured research reports using collaborative LLM agents and Retrieval-Augmented workflows.

The system combines web search, intelligent content extraction, semantic reasoning, and AI-powered report generation to automate complex research tasks.

---

# Features

- Multi-agent AI research workflow
- Autonomous web search and information retrieval
- Intelligent content extraction from websites
- AI-generated structured research reports
- Collaborative LLM agent architecture
- Semantic search and contextual reasoning
- Real-time research automation
- FastAPI-powered scalable backend
- Asynchronous processing pipelines
- Modular and extensible AI system design

---

# Tech Stack

## Languages
- Python

## AI/ML & GenAI
- LangChain
- OpenAI GPT-4o-mini
- Retrieval-Augmented Generation (RAG)
- HuggingFace Embeddings
- Prompt Engineering

## Frameworks & Tools
- FastAPI
- Tavily Search API
- BeautifulSoup
- Requests
- AsyncIO
- Pydantic

## Data Processing
- Pandas
- NumPy

---

# Multi-Agent Architecture

The system consists of multiple AI agents working collaboratively:

## Search Agent
- Performs intelligent web searches using Tavily API

## Reader Agent
- Extracts and cleans content from websites using BeautifulSoup

## Writer Agent
- Generates structured research summaries and reports

## Critic Agent
- Evaluates response quality and improves output reliability

---

# System Workflow

1. User submits a research query
2. Search Agent retrieves relevant sources
3. Reader Agent extracts contextual information
4. Vector embeddings process semantic understanding
5. Writer Agent generates research report
6. Critic Agent validates and refines responses
7. Final structured output delivered to user

---

# Project Structure

```bash
ResearchGPT-AI/
│
├── app.py
├── main.py
├── requirements.txt
│
├── agents/
│   ├── search_agent.py
│   ├── reader_agent.py
│   ├── writer_agent.py
│   └── critic_agent.py
│
├── core/
│   ├── rag_pipeline.py
│   ├── embeddings.py
│   ├── scraper.py
│   └── report_generator.py
│
├── utils/
│   └── helpers.py
│
└── README.md
````

---

# Installation

## Clone Repository

```bash id="q4wsv5"
git clone https://github.com/KaushikDasarii/ResearchGPT-AI.git

cd ResearchGPT-AI
```

---

# Create Virtual Environment

## Windows

```bash id="t64yxu"
python -m venv venv

venv\Scripts\activate
```

## Linux / Mac

```bash id="gkzqj1"
python3 -m venv venv

source venv/bin/activate
```

---

# Install Dependencies

```bash id="rqtxok"
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file and add:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

# Run Application

```bash id="f0bq7f"
python app.py
```

or

```bash id="umq5ji"
uvicorn app:app --reload
```

---

# Future Enhancements

* Browser automation agents
* PDF research ingestion
* Multi-document reasoning
* AI citation generation
* Research memory system
* Autonomous planning agents
* Cloud deployment support

---

# Skills Demonstrated

* Multi-Agent AI Systems
* Generative AI
* Large Language Models (LLMs)
* Retrieval-Augmented Generation (RAG)
* Prompt Engineering
* AI Workflow Orchestration
* FastAPI Backend Development
* Web Scraping & Automation
* Asynchronous Python Programming
* Scalable AI System Design

---

# Author

## Kaushik Dasari

### LinkedIn

https://www.linkedin.com/in/dasari-hari-venkat-kaushik-5061a6342

### GitHub

https://github.com/KaushikDasarii

```
```
