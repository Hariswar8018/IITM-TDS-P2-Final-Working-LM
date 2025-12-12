# 🚀 LLM Quiz Solver – Autonomous Multi-Step Agent for IITM TDS Project

An intelligent, end-to-end autonomous agent that solves the **IIT Madras TDS: Tools in Data Science – LLM Analysis Quiz Project**.

This system receives quiz URLs, extracts instructions, fetches data, performs analysis, generates answers, and submits them — **fully automatically** — across multiple quiz pages.

The solver uses **FastAPI**, **Playwright**, **LangGraph**, **LangChain**, and **Google Gemini 2.5 Flash** to orchestrate reasoning and tool execution.

---

## 🧠 Features

### ✔ Autonomous Quiz Solving
- Follows quiz chains across multiple URLs
- Submits answers and processes evaluator responses
- Detects wrong answers, retries, and moves ahead

### ✔ Scraping & Rendering
- Uses Playwright Chromium to load JavaScript-heavy pages
- Extracts tables, text, scripts, embedded base64, audio, etc.

### ✔ Data Processing
- Processes CSV, PDF, JSON, HTML tables
- Performs numerical/statistical operations
- Handles data cleansing, transformation, and aggregation

### ✔ Visualization & File Handling
- Generates plots/images (base64)
- Downloads files
- Runs dynamically generated Python code safely

### ✔ LLM-Powered Decision Making
- Uses Google Gemini 2.5 Flash for reasoning
- Decides which tool to execute next
- Plans multi-step actions

### ✔ Production Ready
- Dockerized for fast deployment
- Works on Render, Railway, HF Spaces
- Health monitoring + background tasks

---

## 🏗 Architecture

```
┌────────────────────┐
│      FastAPI        │  ← Receives POST {email, secret, url}
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│   LangGraph Agent   │ ← Orchestrates tool usage with LLM
└──────────┬─────────┘
           │
           ├──────────────┬──────────────┬─────────────┬─────────────┐
           ▼              ▼              ▼             ▼             ▼
   [Scraper]      [Downloader]     [Code Exec]   [POST Submit]   [Dep Installer]
```

---

## 📁 Project Structure

```
LLM-Quiz-Solver-Enhanced/
│
├── main.py               # FastAPI server with /solve endpoint
├── agent.py              # LangGraph state machine & LLM orchestration
├── tools/                # All modular tools
│   ├── web_scraper.py
│   ├── download_file.py
│   ├── send_request.py
│   ├── code_generate_and_run.py
│   └── add_dependencies.py
│
├── shared_store.py       # Shared state for timeouts, base64 store
├── requirements.txt
├── pyproject.toml
├── Dockerfile            # Playwright + UV + FastAPI environment
├── README.md
└── etc...
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.10+
- Playwright
- Google Gemini API Key

### 🛠 Local Development

#### 1️⃣ Install dependencies

**Using pip:**
```bash
pip install -r requirements.txt
playwright install chromium
```

**or using uv (recommended):**
```bash
pip install uv
uv sync
uv run playwright install chromium
```

#### 2️⃣ Create `.env` file
```env
EMAIL=your_email_here
SECRET=your_secret_here
GOOGLE_API_KEY=your_gemini_api_key
```

#### 3️⃣ Run server
```bash
uv run main.py
```

Server starts at: **http://0.0.0.0:7860**

---

## 🌐 API Endpoints

### POST `/solve`

Triggers the quiz solver.

**Request Body:**
```json
{
  "email": "your_email@example.com",
  "secret": "your_secret",
  "url": "https://tds-llm-analysis.s-anand.net/quiz-123"
}
```

**Response:**
```json
{
  "status": "ok",
  "message": "Processing started"
}
```

Agent runs in background and solves full quiz chain.

### GET `/healthz`

Health check endpoint for Render / Railway.

**Returns:**
```json
{
  "status": "ok",
  "uptime_seconds": 120
}
```

---

## 🧪 Testing

Test endpoint locally:

```bash
curl -X POST http://localhost:7860/solve \
 -H "Content-Type: application/json" \
 -d '{
       "email": "your_email",
       "secret": "your_secret",
       "url": "https://tds-llm-analysis.s-anand.net/demo"
     }'
```

---

## 🚀 Deployment

### Deploy on Render

1. Create a new **Web Service**
2. Choose **Docker**
3. Add environment variables:
   ```
   EMAIL=your_email
   SECRET=your_secret
   GOOGLE_API_KEY=your_gemini_api_key
   ```
4. Set **Health Check Path** → `/healthz`
5. Leave "Docker Command" empty
6. Deploy

### Deploy on Railway

1. Create new project → Deploy from GitHub
2. Railway auto-detects Docker
3. Add environment variables
4. Deploy

---

## 🧠 How the Agent Works

1. **Fetch quiz page** (Playwright)
2. **Extract instructions** + data
3. **Analyze instructions** using Gemini LLM
4. **Decide tool to call** (scrape, download, visualize, compute)
5. **Generate & execute Python code** when needed
6. **Format answer JSON**
7. **Submit answer**
8. **Read evaluator response**
9. If **next URL given** → repeat
10. If **url = null** → quiz complete

### Handles:
- Timeouts
- Wrong answers
- Long quiz chains
- Multiple file types

---

## ✨ Design Choices

- **LangGraph** → deterministic tool routing
- **Playwright** → JS-rendered quiz pages
- **Background tasks** → avoid HTTP timeouts
- **Docker** → reproducible environment for Chromium
- **UV package manager** → fast dependency installation
- **Fail-safe timeouts** → submit wrong answer intentionally (as required)

---

## 📄 License

MIT License.  
Free to use and modify.

---

## 👤 Author

**Hariswar**  
IIT Madras — Tools in Data Science (TDS) Project  
2025

---

## 🎉 Summary

This project implements a full autonomous agent capable of solving the TDS multi-step quiz evaluation.  
It can scrape, compute, analyze, visualize, and submit answers — **all without user intervention**.

🚀 **Fully working, tested, and evaluation-ready.**
