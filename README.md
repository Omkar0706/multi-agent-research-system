# 🚀 Multi-Agent Research System

An end-to-end AI-powered research assistant built with LangChain and Streamlit that transforms a user-defined topic into a structured research report.

This system combines web search, content extraction, report generation, and critique into a unified pipeline.

---

## 📌 Overview

This project demonstrates how multiple LLM-driven components can be orchestrated into a research automation pipeline.

Given a topic, the system performs:

- Web Search  
- Content Extraction (Scraping)  
- Report Generation  
- Critique & Evaluation  

The result is a structured research report with feedback, generated in seconds.

---

## 🏗️ Architecture

```
├── app.py        # Streamlit UI
├── agents.py     # LLM agents & prompt definitions
├── tools.py      # External tools (search + scraping)
├── pipeline.py   # CLI version of pipeline
└── README.md
```

---

## ⚙️ How It Works

### Pipeline Flow

1. **User Input**
   - Enter a topic (e.g., *"CRISPR gene editing"*)

2. **Search Agent**
   - Uses Tavily API to fetch relevant web results

3. **Reader Agent**
   - Selects a relevant URL
   - Scrapes clean text using BeautifulSoup

4. **Writer Chain**
   - Generates a structured report:
     - Introduction
     - Key Findings
     - Conclusion
     - Sources

5. **Critic Chain**
   - Evaluates the report
   - Returns:
     - Score
     - Feedback
     - Suggestions


---
## 🧠 Design Decisions

- **Agents (Search & Reader)**  
  Use LangChain agents with tools → dynamic decision-making

- **Chains (Writer & Critic)**  
  Simple prompt → model → parser pipeline for reliability

- **Sequential Execution**  
  Not parallel — designed as a **staged research pipeline**

- **State Management**  
  Streamlit uses `st.session_state` to track each stage

---

## 🖥️ UI Features (Streamlit)

- Clean and interactive interface  
- Visual pipeline stages:
  - Waiting ⏳  
  - Running ⚙️  
  - Completed ✅  
- Displays intermediate outputs:
  - Search results  
  - Scraped content  
  - Final report  
  - Critique  

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit  
- **LLM Framework:** LangChain  
- **Search API:** Tavily  
- **Web Scraping:** requests + BeautifulSoup  
- **Language:** Python  

---

## 🚀 Installation

```bash
git clone https://github.com/Omkar0706/multi-agent-research-system.git
cd multi-agent-research-system
```
Install dependencies:
 
```bash
pip install -r requirements.txt
```

Set environment variables in `.env` file:

```bash
OPENAI_API_KEY=your_api_key  
TAVILY_API_KEY=your_api_key  
```
---

## ▶️ Usage

Run Streamlit app:
```bash
streamlit run app.py  
```
Run CLI version:
```bash
python pipeline.py  
```
---

## 📊 Example

Input:
```bash  
CRISPR gene editing  
```
Output:  
- Structured research report  
- Sources from web  
- Critique score + feedback  

---

## ⚠️ Limitations

- Sequential pipeline (not true parallel multi-agent system)  
- Depends on quality of search results  
- No retry/fallback strategy  
- Limited citation verification  
- Scraping may fail for some websites  

---

## 🔮 Future Improvements

- Parallel agent execution  
- Multi-source aggregation & ranking  
- Better citation validation  
- Retry & fallback mechanisms  
- Memory-based research refinement  
- Export reports (PDF/Markdown)  

---

## 💡 Use Cases

- Academic research drafts  
- Topic exploration  
- AI-powered content generation  
- Learning LangChain pipelines  

---

## 🤝 Contributing

Contributions are welcome.

- Fork the repository  
- Create a new branch  
- Make your changes  
- Submit a pull request  

---

## 📬 Contact

LinkedIn: https://www.linkedin.com/in/omkar-prasad-choudhury-54a05b345/  
GitHub: https://github.com/Omkar0706  

---

## ⭐ Support

If you found this project helpful, give it a star on GitHub.           