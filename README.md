# ADK Agent Harness v1

> A production-ready harness for building Google ADK agents with GCS-backed instructions, session memory, skills, context libraries, token receipts, and a full testing stack.
>
> **First agent shipped:** `architect_agent` — a Gemini-powered software architect that reads from GCS, remembers sessions, and invokes structured skills.

---

## What This Is

The harness is a reusable scaffold for ADK agents. Every agent in this repo shares:

- **Hot-reload instructions** — system prompts live in GCS, not in code. Change a prompt without redeploying.
- **Token receipts** — every agent run logs tokens, cost, and latency to a local JSONL file.
- **Session memory** — agents write and read dated session files to GCS so they remember prior work.
- **Skills library** — structured workflow instructions loaded on demand from GCS.
- **Context library** — project-specific reference docs loaded on demand from GCS.
- **Dual system prompts** — a shared global prompt + an agent-specific identity prompt, merged at runtime.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        adk web .                                │
│                  (or adk api_server .)                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
              ┌────────────▼────────────┐
              │      root_agent         │
              │  (e.g. architect_agent) │
              └──┬──────────┬───────────┘
                 │          │
    ┌────────────▼──┐  ┌────▼────────────────────────────────────┐
    │  before_model │  │              tools                      │
    │  callbacks    │  │  write_session_memory  read_session_mem │
    │  ─────────── │  │  invoke_skill          read_context_doc │
    │  start_time   │  │  get_current_datetime  search_specialist│
    │  timestamp_  │  └─────────────────────────────────────────┘
    │  inject       │
    └───────────────┘
                 │
    ┌────────────▼────────────────────────────────────────────────┐
    │  after_model_callback: receipt_callback                     │
    │  → logs/receipts/{agent_name}.jsonl                         │
    └─────────────────────────────────────────────────────────────┘
                 │
    ┌────────────▼────────────────────────────────────────────────┐
    │  Google Cloud Storage                                       │
    │  ADK_Agent_Bundle_1/                                        │
    │  ├── globals/                                               │
    │  │   ├── global_agent_system_prompt.md                      │
    │  │   └── skills/                                            │
    │  │       ├── SKILL_INDEX.md                                 │
    │  │       └── SESSION_UPDATE_SKILL/SKILL.md                  │
    │  └── architect_agent/                                       │
    │      ├── architect_agent_system_prompt.md                   │
    │      ├── sessions/session-YYYY-MM-DD.md                     │
    │      └── context/APP_ARCHITECTURE_MANUAL.md                 │
    └─────────────────────────────────────────────────────────────┘
```

---

## Quick Start

```bash
# 1. Clone and enter the repo
git clone <repo-url> && cd adk-agent-harness-v1

# 2. Create and activate venv
python -m venv .venv && source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Authenticate with Google Cloud
gcloud auth application-default login

# 5. Set environment variables (per-agent .env file)
# Edit architect_agent/.env — confirm GCS_BUCKET_NAME and GCS_BASE_FOLDER are set

# 6. Start the dev UI
adk web .
```

Then open `http://localhost:8000`, select `architect_agent`, and start chatting.

---

## Agents

| Agent | Model | Primary Role | Key Tools |
|-------|-------|-------------|-----------|
| `architect_agent` | gemini-3-flash-preview | Software architect — session memory, skills, context | 6 custom tools + search sub-agent |
| `jarvis_agent` | gemini-2.5-flash | General assistant with web search | `google_search` |
| `ghl_mcp_agent` | gemini-2.5-flash | GoHighLevel CRM assistant (Rico) | MCP toolset via `MCPToolset` |
| `product_agent_rico_1` | gemini-2.5-flash | Product specialist | `fetch_context` |

**architect_agent is the primary agent.** The others are earlier builds or specialized integrations.

---

## Repo Structure

```
adk-agent-harness-v1/
├── architect_agent/          # Primary agent — fully built out
│   ├── agent.py              # Agent definition, callbacks, tools wiring
│   ├── tools.py              # All custom FunctionTools
│   ├── __init__.py           # Exports root_agent (required by ADK)
│   ├── MANUAL_TEST_PLAN.md   # 7-scenario manual smoke test
│   └── ARCHITECT_SMOKE_TEST.evalset.json  # Golden eval cases
├── jarvis_agent/             # Web search agent
├── ghl_mcp_agent/            # GoHighLevel CRM agent
├── product_agent_rico_1/     # Product context agent
├── callbacks/
│   └── receipt_callback.py   # Token/cost/latency logging + timestamp injection
├── utils/
│   ├── gcs_utils.py          # GCS read/write, fetch_dual_instructions
│   ├── token_calculator.py   # Token counting via Vertex AI API
│   └── run_receipt.py        # Receipt creation, formatting, persistence
├── scripts/
│   ├── usage_report.py       # Daily usage table from JSONL receipts
│   └── run_stark_evals.py    # Stark Eval Runner — custom metrics + reports
├── tests/                    # 81 unit tests (pytest)
├── evals/reports/            # Timestamped eval results (.json + .md)
├── logs/receipts/            # Per-agent JSONL receipt logs
├── reports/usage_reports/    # Saved usage report text files
└── docs/HARNESS_v1_DOCS/     # Full documentation (10 files)
```

---

## Key Capabilities

| Capability | How It Works |
|-----------|-------------|
| Hot-reload prompts | `instruction=get_live_instructions` — callable fetches from GCS on every request |
| Session memory | `write_session_memory` / `read_session_memory` tools read/write dated GCS files |
| Skills | `invoke_skill(skill_name)` loads a SKILL.md from GCS on demand |
| Context docs | `read_context_doc(doc_name)` loads a project reference doc from GCS |
| Timestamp injection | `get_timestamp_inject_callback()` prepends `[SYSTEM_TIMESTAMP:]` to every request |
| Token receipts | `get_receipt_callback()` logs all runs to `logs/receipts/{agent}.jsonl` |
| Usage reporting | `python scripts/usage_report.py` prints daily token + cost table |
| Web search | `search_specialist` sub-agent wraps `google_search` (required by ADK v1.13.0) |
| Custom evals | `python scripts/run_stark_evals.py` — 7 metrics (5 deterministic + 2 LLM judge), baseline comparison |

---

## Environment Variables

Each agent folder has its own `.env` file. Required variables:

```bash
GOOGLE_GENAI_USE_VERTEXAI=TRUE    # Must be set — routes to Vertex AI
GCS_BUCKET_NAME=<your-bucket>     # GCS bucket holding all prompts/memory
GCS_BASE_FOLDER=<your-folder>     # Root folder inside the bucket
```

Auth is handled by ADC locally (`gcloud auth application-default login`) or attached service account on Cloud Run.

---

## Documentation

Full docs live in `docs/HARNESS_v1_DOCS/`:

| File | Contents |
|------|---------|
| `01_ARCHITECTURE.md` | System design — dual instructions, hot-reload, callback chain, sub-agent pattern |
| `02_FILE_STRUCTURE.md` | Annotated repo tree + GCS bucket layout with path conventions |
| `03_AGENTS.md` | All 4 agents — model, tools, callbacks, instruction source, role |
| `04_TOOLS.md` | Every tool: signature, params, returns, side effects, GCS paths |
| `05_SKILLS_AND_CONTEXT.md` | Skills system + context library — when to use which, naming, adding new |
| `06_SESSION_MEMORY.md` | Session memory deep dive — GCS files, read/write behavior, local vs GCS distinction |
| `07_PROMPTS.md` | Prompt architecture — dual system, delimiter, hot-reload, timestamp injection |
| `08_TESTING_AND_EVALS.md` | Three-layer testing strategy, Stark Eval Runner, ADK eval failure history, baseline results |
| `09_OPERATIONS.md` | Day-to-day ops — startup, GCS management, receipts, usage reports, troubleshooting |
| `10_EVAL_RUN_MANUAL.md` | Step-by-step eval guide — commands, output format, adding cases/metrics, interpreting scores |

### Research Reports

| File | Contents |
|------|---------|
| `docs/AGENT_HELPERS/RESEARCH_VERTEX_AI_EVALUATION.md` | Vertex AI Evaluation with LLM-as-a-Judge — custom metrics, integration, cost |
| `docs/AGENT_HELPERS/RESEARCH_VERTEX_MEMORY_BANK.md` | Vertex Memory Bank + RAG Engine — comparison, ADK integration, MCP portability |

---

## Eval Quick Start

```bash
# Run all 7 custom metrics against all golden cases
python scripts/run_stark_evals.py

# Deterministic only (free, instant)
python scripts/run_stark_evals.py --metrics session_memory_tool_use,skill_invocation_tool_use,context_doc_tool_use,engineer_prompt_format,temporal_awareness

# LLM judge only (~$0.05 in Gemini tokens)
python scripts/run_stark_evals.py --metrics stays_in_role,scope_discipline
```

See `docs/HARNESS_v1_DOCS/10_EVAL_RUN_MANUAL.md` for the full guide.

---

## V2 Roadmap

V1 is complete. V2 (separate repo clone) will focus on:

1. **Vertex Memory Bank** — replace GCS session files with managed memory (`VertexAiMemoryBankService`)
2. **Managed RAG** — Vertex AI RAG Engine for document grounding (Open Brain concept)
3. **Google Dev Docs MCP** — MCP server for Google developer documentation access
4. **GitHub MCP** — architect agent can look up code in GitHub repos directly

---

*ADK Agent Harness v1 — Stark Industries AI App Factory*
