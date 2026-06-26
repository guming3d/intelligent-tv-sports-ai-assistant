# Intelligent TV Sports AI Assistant — Microsoft Foundry POC

A runnable proof‑of‑concept that demonstrates **Microsoft Foundry as a production‑ready
agent platform**, built around a generic **Intelligent TV remote‑key sports assistant**
scenario: a viewer presses a single AI key on the remote and asks, in natural language,
about the program guide, live scores, player/team background, and what to watch.

The full POC — code, infrastructure, scripts, evaluation data, and docs — lives in
[`poc/`](poc/). Start with **[poc/README.md](poc/README.md)**.

```
.
├── 1.2026-04-14.json   # sample EPG feed consumed by poc/scripts/build_kb_docs.py
└── poc/                # the proof-of-concept (LangGraph + Microsoft Agent Framework twins)
```

## Highlights

| # | Foundry capability | Where it shows up |
|---|--------------------|-------------------|
| 1 | **Foundry IQ** — agentic knowledge retrieval | `poc/src/tools/foundry_iq.py` |
| 2 | **Web IQ** — latest web / news / images | `poc/src/tools/webiq.py` |
| 3 | **Agent Optimizer** — eval‑driven tuning | `poc/src/.agent_configs/` + `poc/src/eval.yaml` |
| 4 | **Evaluation & Monitoring** — batch + continuous eval, tracing | `poc/src/main.py` + `poc/data/eval/` |
| 5 | **Memory** — cross‑session viewer personalization | `poc/src/tools/memory.py` |

Two hosted-agent variants expose the same seven tools:

* **LangGraph** — `poc/src/` (`intelligent-tv-assistant-langgraph`)
* **Microsoft Agent Framework + Agent Harness** — `poc/src-maf/` (`intelligent-tv-assistant-maf`)

Both run **live** (real Foundry project + model + Foundry IQ + Web IQ) or fully
**offline** with deterministic local stubs — no Azure setup required.

## Architecture

A single AI key on the TV remote sends a natural-language query to a **Foundry hosted
agent** (the `responses` protocol). The agent runs a tool-calling loop over seven tools;
each tool talks to a real Azure / Foundry service in **live** mode, or to a deterministic
local stub in **offline** mode. Optimization and observability wrap the whole agent.

```mermaid
flowchart TB
    Remote["📺 Intelligent TV remote AI key<br/>natural-language query"]

    subgraph Foundry["Microsoft Foundry — hosted agent · responses protocol"]
        direction TB
        Agent["Agent runtime<br/>LangGraph (src/) or<br/>Agent Framework + Harness (src-maf/)"]
        Model["Chat model<br/>gpt-4.1-mini (live) / deterministic router (offline)"]
        subgraph Tools["Tool-calling loop — 7 tools"]
            direction LR
            T1["foundry_iq_search"]
            T2["webiq_search"]
            T3["query_schedule"]
            T4["get_live_scores"]
            T5["tune_to_channel"]
            T6["remember_viewer_preference"]
            T7["recall_viewer_preferences"]
        end
        Agent <--> Model
        Agent --> Tools
    end

    subgraph Services["Azure / Foundry services — live mode"]
        IQ["Foundry IQ<br/>Azure AI Search knowledge base<br/>EPG / titles library"]
        Web["Web IQ<br/>api.microsoft.ai<br/>web · news · images"]
        Mem["Foundry Memory store<br/>beta.memory_stores"]
        Dev["Device / EPG / live-scores<br/>back ends"]
    end

    subgraph Offline["Offline fallback — no Azure"]
        KBd["data/kb/ docs"]
        WebStub["labelled web stub"]
        MemJson["data/memory/*.json"]
    end

    Opt["Agent Optimizer<br/>.agent_configs/ + eval.yaml"]
    Obs["Evaluation &amp; Monitoring<br/>OpenTelemetry → App Insights"]

    Remote -->|responses API| Agent
    Agent -->|answer + trace ID| Remote

    T1 --> IQ
    T2 --> Web
    T3 --> Dev
    T4 --> Dev
    T5 --> Dev
    T6 --> Mem
    T7 --> Mem

    T1 -. offline .-> KBd
    T2 -. offline .-> WebStub
    T6 -. offline .-> MemJson
    T7 -. offline .-> MemJson

    Opt -. tunes instruction/model .-> Agent
    Foundry --> Obs
```

### Example interaction

A viewer asks (in Chinese) what's on tonight, plus a recommendation and the latest news —
the model chains several tools in one turn, then answers in concise, TV-friendly language:

```mermaid
sequenceDiagram
    actor V as Viewer
    participant A as Hosted agent
    participant M as Chat model
    participant IQ as Foundry IQ
    participant W as Web IQ
    participant Mem as Memory store
    participant O as App Insights

    V->>A: "今晚 DR1 有什么? 推荐 + 最新新闻"
    A->>M: prompt + tool schemas
    M-->>A: call query_schedule
    A->>A: read EPG schedule
    M-->>A: call foundry_iq_search
    A->>IQ: retrieve grounded titles
    IQ-->>A: matching programs
    M-->>A: call webiq_search
    A->>W: latest news + images
    W-->>A: headlines + image URLs
    M-->>A: call recall_viewer_preferences
    A->>Mem: recall (viewer scope)
    Mem-->>A: stored preferences
    M-->>A: final TV-friendly answer (zh)
    A-->>V: answer + trace ID
    A->>O: OpenTelemetry spans
```

## Quickstart (offline)

```powershell
cd poc
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -U langchain langgraph requests pyyaml
.\.venv\Scripts\python.exe scripts\build_kb_docs.py
$env:PYTHONIOENCODING="utf-8"; $env:POC_OFFLINE="1"
.\.venv\Scripts\python.exe scripts\smoke_local.py
```

See **[poc/README.md](poc/README.md)** for the live deploy path, the Agent Framework
variant, evaluation, and architecture details.

## Disclaimer

This is a demonstration proof‑of‑concept using synthetic / sample data. It is not an
official Microsoft product and is provided as‑is for educational purposes.
