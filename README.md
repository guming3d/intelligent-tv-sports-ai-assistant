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
