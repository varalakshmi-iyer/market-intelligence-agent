# Market Intelligence Agent

---

## What this repo is

This repo contains two Jupyter notebooks that solve the **same problem** using two different AI orchestration frameworks, deliberately, to understand the trade-offs between them.

**The problem:** Fetch live Indian market data (Nifty 50, Gold rate, INR/USD) using a real browser and summarize it in plain English for an investor.

**The two approaches:**
- `sidekick_langchain.ipynb` — LangChain Agent (ReAct loop, LLM controls the flow)
- `sidekick_langgraph.ipynb` — LangGraph (explicit graph, you control the flow)

---

## Notebooks

### 1. `sidekick_langchain.ipynb` — SideKick v1 (LangChain)

A conversational market agent built using LangChain's core primitives.

**What it demonstrates:**

| Concept | How it's used |
|---|---|
| `@tool` decorator | Registers Playwright scrapers as LLM-callable tools |
| ReAct Agent | LLM autonomously decides which tool to call and when |
| AgentExecutor | Runs the Thought → Action → Observation loop |
| PromptTemplate | Structures the ReAct reasoning format |
| ConversationBufferMemory | Remembers full chat history across turns |
| LCEL pipe `\|` | `parallel_fetch \| prompt \| llm \| parser` |
| RunnableParallel | Fetches Nifty + Gold + INR simultaneously |
| RunnableLambda | Wraps async scrapers as Runnables |
| StrOutputParser | Converts LLM output to clean string |
| Async Playwright | Headless Chromium browser for live data scraping |

**Two approaches in one notebook:**
- **Agent** — dynamic, LLM decides which tool to call based on user intent
- **LCEL Pipeline** — fixed, parallel fetch of all 3 sources then summarize

**Data sources scraped:**
- Nifty 50 → Yahoo Finance (`^NSEI`)
- Gold Futures → Yahoo Finance (`GC=F`) converted to INR/10g
- USD/INR → Yahoo Finance (`INR=X`)

---

### 2. `sidekick_langgraph.ipynb` — SideKick v2 (LangGraph)

The same market agent rebuilt as an explicit stateful graph.

**What it demonstrates:**

| Concept | How it's used |
|---|---|
| `StateGraph` | Graph builder — registers nodes and edges |
| `TypedDict` State | Shared whiteboard (nifty_data, gold_data, inr_data, messages) |
| Nodes | `fetch_nifty`, `fetch_gold`, `fetch_inr`, `check_retry`, `summarize` |
| `add_edge` | Fixed paths: fetch_nifty → fetch_gold → fetch_inr → check_retry |
| `add_conditional_edges` | Retry loop: routes back to fetch_nifty if data is missing |
| Cycle (retry loop) | Loops back up to 2 times if any scraper fails |
| `MemorySaver` | Checkpoints full state after every node |
| `thread_id` | Isolates state per conversation / per user |
| `graph.get_state()` | Retrieves checkpointed state for inspection or resume |
| `START` / `END` | Graph boundary sentinels |

**Graph flow:**

```
START
  → fetch_nifty
  → fetch_gold
  → fetch_inr
  → check_retry ──→ (if data missing & retry < 2) ──→ fetch_nifty (loop)
       │
       └──→ (all data available OR retry limit hit) ──→ summarize
  → END
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| AI Orchestration | LangChain 0.3.x, LangGraph |
| LLM | OpenAI GPT-4o-mini via `langchain-openai` |
| Browser Automation | Playwright (async, headless Chromium) |
| Async Support | `nest_asyncio` (Jupyter-compatible asyncio) |
| Checkpointing | `MemorySaver` (swap for `SqliteSaver` in production) |
| Environment | Python 3.12, `uv` package manager |

---
