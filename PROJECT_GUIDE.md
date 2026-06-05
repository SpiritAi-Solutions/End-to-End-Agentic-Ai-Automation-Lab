# 📘 Project Guide — End-to-End Agentic AI & Automation Lab

How every module works and how to run it. Download/keep this file at repo root.

---

## 0. One-Time Setup

```bash
# 1. Clone
git clone https://github.com/SpiritAi-Solutions/End-to-End-Agentic-Ai-Automation-Lab.git
cd End-to-End-Agentic-Ai-Automation-Lab

# 2. Virtual env (Python 3.10+)
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# 3. Per-module deps — most modules have their own requirements.txt
cd <module-folder>
pip install -r requirements.txt   # if present

# 4. API keys — copy .env.example to .env in the module (when present)
#    Common keys used across modules:
#    OPENAI_API_KEY, ANTHROPIC_API_KEY, TAVILY_API_KEY,
#    HUGGINGFACE_TOKEN, LLAMA_CLOUD_API_KEY, MEM0_API_KEY
```

> Dependencies vary per module. There is **no single global requirements.txt** — install inside the module you are running.

---

## How to run, by file type

| File type | What it is | How to run |
|-----------|-----------|------------|
| `*.ipynb` | Jupyter notebook (lessons/experiments) | `jupyter lab` or open in VS Code, run cells top-to-bottom |
| `*.py` (script) | Standalone script | `python file.py` |
| `app.py` / `main.py` (FastAPI) | API backend | `uvicorn app:app --reload` (or `fastapi dev`) |
| `*.py` with `st.` (Streamlit) | Web UI | `streamlit run app.py` |
| `mcp_server.py` | MCP server | `python mcp_server.py` (stdio transport) or via MCP client |
| `*.json` (n8n) | n8n workflow export | Import into n8n UI (`Workflows → Import from File`) |
| `docker-compose.yml` | Service stack (Postgres/Redis/etc.) | `docker compose up -d` |
| `alembic/` | DB migrations | `alembic upgrade head` |

---

## Module-by-Module

### Foundations

**`01-Pydantic-Data-Validation`** — Data validation + structured LLM outputs. Notebooks on field/model validators, computed fields, nested models.
Run: open `pydantic.ipynb` and `Pydantic-Intermediate/*.ipynb` in Jupyter.

**`02-LangChain-Basics`** — Embeddings, vector DBs (FAISS, Pinecone), RAG from scratch.
Run: notebooks per subfolder (`2.1`–`2.4`). Pinecone subfolder needs `PINECONE_API_KEY`.

**`2.5-LangChain-v1.0.0.1`** — LangChain v1 agents: create-agent, production-ready agent, advanced-agent (MCP), ReportLab PDF builder.
Run: scripts via `python <file>.py`; `advanced-agent/01-MCP/mcp_server.py` is an MCP server.

**`3.5-Quickstart-LangGraph-v.1.2`** — LangGraph v1.2 quickstart notebooks.

### LangGraph

**`03-LangGraph-Introduction`** — StateGraphs, workstations, tools, multi-tool calling.
Run: notebooks in `3.1`–`3.4`.

**`04-LangGraph-Agentic-Workflows`** — Agentic RAG, multi-agent network/supervisor patterns, Human-in-the-Loop (HITL), Corrective RAG.
Run: notebooks per subfolder.

**`13-e2e-Project-Deep-Agents-With-LangGraph`** — Deep agents; `notebooks/` lessons + `src/` package.
Run: notebooks; `src` importable as a package.

**`13-e2e-Relaible-agent-LangGraph`** — Observation, evaluation, reliable apps (LangSmith).

**`14-e2e-Project-Build-Your-Own-Ambient-Agent`** — Background autonomous agent; `notebooks/` + `src/`.

### AutoGen

**`05-Autogen-Introduction`** — Async, agents, tools, teams. Notebooks per subfolder.

**`06-Autogen-HITL-and-Agentic-Orchestrator`** — RoundRobin, HITL, Selector Group Chat, graph-based agents, Docker code execution.
Note: `05-DockerCodeRunsAgents` needs Docker running.

**`07-End-To-End-Projects-Autogen`**
- `01-analyser-GPT-Modular-architecture` — Streamlit GPT analyzer. Run: `streamlit run app.py` (needs Ollama + Docker per its README).
- `02-Ai-Interviewer` — AI interviewer project.

**`08-Advanced-Autogen-Team`** — Swarm + Society of Mind teams.

**`09-Autogen-RAG-and-Memory-mem0`** — AutoGen + `mem0` cross-session memory. Run: `mem0-memory.ipynb` (needs `MEM0_API_KEY`).

### MCP & Automation

**`10-MCP-All-You-Need`** — MCP across AutoGen + LangChain: Lead Collector, FireCrawl MCP, Playwright MCP, build-your-own web-search MCP.
Run: each subfolder has its own server/client script.

**`11-MCP-based-End-to-End-Industry-Grade-Products`** — FastAPI + MCP backend, ngrok exposure. Run: `uvicorn` on `src/` app; `how-ngrok-work` for tunneling.

**`11.5-Advanced-MCP-ownMCPs`** — Build own MCP servers (local + cloud) and clients.
- `00-Locla-mcp-Server` — local servers (basics, expense-tracker)
- `01-Cloud-mcp-server` — cloud-deployed MCP
- `03-MCP-Clients/clients.py` — client connecting to the servers
Run: start a server (`python main.py`), then run the client.

**`12-n8n`** — Low-code automations (JSON workflow exports).
Run: import `*.json` into your n8n instance. Includes Chain-of-Agents, social-media automation, Telegram todo bot, email automation.

### Browser, Guardrails, Voice

**`15-Browser-Automations-Through-AI-Agent`** — Browser-use AI + Playwright automation.
Run: `Bwoswer-use-ai/basics.py` via `python basics.py` (installs/uses a browser driver).

**`16-Google-Agent-Development-Kit`** / **`Google-Agent-Guide`** — Google ADK agents.

**`17-Guardrails-for-llm`** — NeMo Guardrails basics + guardrails-with-RAG.
Run: notebooks; needs guardrails config files.

**`25-STT-TTS`** — Speech-to-text / text-to-speech (`voice-TTS`).

### Production RAG

**`19-Productions-RAG`** — Industry RAG: LlamaParse, BM25/Hybrid, HyDE, chunking, reranking, RAG-with-memory.
- `01-Documents-Parsing-LlamaParse` — parsing (needs `LLAMA_CLOUD_API_KEY`)
- `03-BM25`, `04-Industy-Practice-Rag/notebooks/*` — pipelines
- `backend/` — FastAPI service (run with `uvicorn`)
- `99-web-personal-ai-assistant-rag-powered` — web assistant app

### LLM Fine-Tuning & Serving

**`21-LLM-Deployment-vLLM`** — Serve models with vLLM, access via LangChain SDK.
Run: start vLLM server, then call from client (GPU recommended).

**`22-LLM-FineTune-Deployment`** — Fine-tuning.
- `01-Unsloth-LoRA-vLLM` — Unsloth + LoRA training (`*.ipynb`); outputs/checkpoints saved under `00-Experiments/outputs`
- `02-HF-Pipeline-LoRA-vLLM` — HuggingFace pipeline LoRA; adapters + checkpoints saved
Run: notebooks on a GPU machine (CUDA). Checkpoints are HF-format auto-generated model cards.

### Full-Stack End-to-End Products

**`18-e2e-chatbot-mem0-tools-HITL-MCP-RAG`** — Progressive chatbot build: basic → streaming → Streamlit UI → Postgres persistence → knowledge base → HITL → memory → subgraph.
- `chatbot_backend/` — the assembled backend
Run: per-stage folders are lessons; backend via its run script. Persistence stages need Postgres (`docker compose up -d`).

**`20-e2e-Productions-grade-ATS`** — Applicant Tracking System: Alembic + SQLModel + LangGraph.
Run:
```bash
cd 20-e2e-Productions-grade-ATS
pip install -r requirements.txt
docker compose up -d            # Postgres + MailHog (if compose present)
alembic upgrade head            # apply migrations
# then run the app / experiments_notebook.ipynb
```
`graph/` = LangGraph pipeline, `data-jd/` = job descriptions, `alembic/` = migrations.

**`23-e2e-multi-agent-plan-research-write-blog`** — Multi-agent blog writer + web frontend.
- `src/` — agent backend
- `frontend/` — web UI
- `notebooks/` — experiments
Run: start backend (`uvicorn`/`python`), then frontend (`npm install && npm run dev` if Node frontend).

**`24-SynapseAI-parsitence-chatbot`** — API-first FastAPI chatbot, complex graph routing, Redis caching.
Run:
```bash
cd 24-SynapseAI-parsitence-chatbot
pip install -r requirements.txt
docker compose up -d            # Postgres + Redis (if compose present)
uvicorn app.main:app --reload   # adjust to actual app path
pytest                          # tests/ present
```
`app/` = source, `system-diagram/` = architecture, `tests/` = pytest suite.

**`26-Redis-All-You-need-to-Know`** — Redis deep-dive: pub/sub, rate-limiter, Celery doc-processing, WS/SSE.
Run: `docker compose up -d` (Redis) then run each subfolder's script; Celery folders need a worker: `celery -A <app> worker`.

### Utility

**`99-MakeFile-Setup`** — Makefile + sample `mypackage` packaging.
Run: `make <target>`.

---

## Quick "what do I run" cheat sheet

- **Just learning a concept?** → open that module's `.ipynb` in Jupyter/VS Code.
- **API backend (18/19/20/23/24)?** → `uvicorn` after `docker compose up -d` + migrations.
- **Streamlit UI (07, some 18)?** → `streamlit run app.py`.
- **n8n (12)?** → import JSON into n8n.
- **Fine-tuning (21/22)?** → GPU + notebook.
- **MCP (10/11/11.5)?** → start server script, run client.

> Exact entry filenames vary per module — check each module's own `README.md`/`readme.md` when present.
