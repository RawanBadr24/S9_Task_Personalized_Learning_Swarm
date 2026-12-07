# AI Personalized Learning Resource Discovery (Swarm `StateGraph`)

An AI-powered learning resource discovery and roadmap-generation notebook built with a custom **LangGraph `StateGraph` Swarm** architecture and local **Ollama** inference. Five specialist agents collaborate via direct peer-to-peer `Command(goto=...)` handoffs to analyze a learner's profile, search across multiple platforms, evaluate and rank real learning resources, and generate a structured, progressive roadmap exported to **PDF** with clickable links.

## Architecture

```text
START
  └─▶ [active_agent router (default: information_agent)]
        └─▶ information_agent
              └─▶ searching_agent ◀──┐ (refined search loop, max 2 attempts)
                    └─▶ evaluation_agent ──┘
                          └─▶ ranking_agent
                                └─▶ learning_path_agent ──▶ END (PDF Export)
```

### Specialist Agents

1. **Information Agent (`information_agent` — Default Active):** Analyzes the learner's goal, current level, interests, preferred formats, weekly hours, and target duration to extract prerequisites, competencies, and search queries.
2. **Searching Agent (`searching_agent`):** Queries GitHub, Hugging Face, YouTube, and Tavily Web Search, deduplicating candidate URLs.
3. **Evaluation Agent (`evaluation_agent`):** Scores candidate resources (1–5) for relevance and level fit while preserving exact URLs. Hands back to `searching_agent` with refined queries if fewer than 5 strong matches are found.
4. **Ranking Agent (`ranking_agent`):** Orders approved resources from best to worst based on learner alignment.
5. **Learning Path Agent (`learning_path_agent`):** Builds a progressive multi-stage roadmap strictly using verified URLs and exports `personalized_learning_roadmap.pdf`.

## Features

- **Peer-to-Peer Swarm Handoffs:** Uses LangGraph `StateGraph` and `Command(goto=...)` transitions without a central Supervisor bottleneck.
- **Automatic Model Fallback:** Initializes `llama3.1:8b` via Ollama first and automatically falls back to `llama3.2:latest` if pulling or running the 8B model raises an error.
- **Multi-Platform Resource Discovery:** Searches GitHub, Hugging Face, YouTube Data API v3, and Tavily Search API.
- **Strict URL Verification:** Sanitizes and validates every roadmap URL against actual search results to eliminate hallucinated links.
- **PDF Roadmap Export:** Generates `personalized_learning_roadmap.pdf` with stage objectives, practice activities, completion criteria, ranked resource tables, and clickable links.

## Technology Stack

- Python 3.10+
- LangChain & LangGraph (`StateGraph`, `Command`, `InMemorySaver`)
- Ollama (`llama3.1:8b` primary / `llama3.2:latest` fallback)
- GitHub REST API, Hugging Face Hub API, YouTube Data API v3, Tavily Search API
- ReportLab (PDF generation)

## Repository Structure

```text
.
├── Personalized_Learning_Swarm_StateGraph.ipynb   # Main Colab notebook
├── README.md                                      # Project documentation
└── requirements.txt                               # Python dependencies
```

## Setup & Usage

### Run on Google Colab (Recommended)

1. Open `Personalized_Learning_Swarm_StateGraph.ipynb` in Google Colab:
   `https://colab.research.google.com/github/<your-username>/S9_Task_Personalized_Learning_Swarm/blob/main/Personalized_Learning_Swarm_StateGraph.ipynb`
2. *(Optional)* In the Colab **Secrets** panel (key icon), add any of the following credentials and enable notebook access:
   - `GITHUB_TOKEN` (higher GitHub search rate limits)
   - `YOUTUBE_API_KEY` (enables YouTube video discovery)
   - `TAVILY_API_KEY` (enables Tavily web search)
   - `HF_TOKEN` (authenticated Hugging Face access)
   *(GitHub and Hugging Face public searches still work without API keys, and Ollama runs locally with no LLM API key required.)*
3. Edit `learner_profile` in **Section 5** with your goal, level, interests, and schedule.
4. Run all cells from top to bottom. At the end, `personalized_learning_roadmap.pdf` is saved and automatically downloaded.

### Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/S9_Task_Personalized_Learning_Swarm.git
   cd S9_Task_Personalized_Learning_Swarm
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Install [Ollama](https://ollama.com/), start the server (`ollama serve`), and pull the model (`ollama pull llama3.1:8b` or `ollama pull llama3.2:latest`).
5. Open `Personalized_Learning_Swarm_StateGraph.ipynb` in Jupyter or VS Code and run all cells.
