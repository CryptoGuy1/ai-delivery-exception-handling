# AI-Powered Last-Mile Delivery Exception Handling System

A multi-agent AI system that automates the end-to-end handling of delivery exceptions in last-mile logistics — from detection through resolution to personalized customer communication — using LangGraph orchestration, RAG-powered policy retrieval, and structured LLM reasoning.

## Business Problem

In last-mile logistics, roughly **10% of all shipments** encounter delivery exceptions: failed attempts, address mismatches, damaged packages, refused deliveries, and weather delays. Each failed delivery costs direct reattempt expenses, while the downstream impact is far steeper — consumers stop shopping with a retailer after just **2–3 failed deliveries**.

Despite these costs, most organizations still handle exception triage manually. Operations staff read through messy driver notes, cross-reference customer profiles, consult internal playbooks, decide on a resolution, and draft notifications — all under time pressure. A VIP customer with a perishable package and a broken gate code on a second attempt requires a fundamentally different resolution than a standard customer's first failed attempt — but manual processes treat them with the same slow, inconsistent workflow.

## Solution Architecture

The system uses a **hierarchical multi-agent architecture** built on LangGraph with four specialized agents coordinated by a central orchestrator:

```
                    ┌─────────────┐
                    │ Preprocessor │
                    │  (Python)    │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
              ┌────►│ Orchestrator │◄────┐
              │     │  (Router)    │     │
              │     └──┬───┬───┬──┘     │
              │        │   │   │        │
     ┌────────▼──┐  ┌──▼───▼┐ ┌▼───────┴───┐
     │ Resolution │  │Critic │ │Communication│
     │   Agent    │◄─┤ Agent │─►   Agent     │
     │(GPT-4o-mini)│ │(GPT-4o)│ │(GPT-4o-mini)│
     └────────────┘  └───────┘ └─────────────┘
```

### Agent Roles

| Agent | Model | Purpose |
|-------|-------|---------|
| **Preprocessor** | Python (no LLM) | Deduplicates scan events, consolidates multi-row shipments, filters noise, runs prompt injection guardrails |
| **Resolution Agent** | GPT-4o-mini | Classifies exceptions and selects resolution actions (reschedule, reroute, replace, return) based on playbook rules |
| **Communication Agent** | GPT-4o-mini | Generates personalized customer notifications calibrated to tier and severity |
| **Critic Agent** | GPT-4o | Validates resolution decisions and communication quality; can ACCEPT, ESCALATE, or send back for REVISION |
| **Orchestrator** | Python (no LLM) | Deterministic routing through the pipeline with conditional branching and revision loops |

### Key Design Decisions

- **Separation of concerns**: Each agent has a focused mandate with no goal conflicts
- **Data isolation via views**: PII (customer names) is only accessible to the Communication Agent through a view-based access control system
- **Deterministic escalation**: A rule engine evaluates hard-coded business rules independently from LLM judgment
- **Critic-driven quality gates**: Resolution and communication outputs are validated before finalization, with a revision loop (max 2 retries) for self-correction
- **Prompt injection guardrails**: All free-text fields and RAG chunks are scanned for injection keywords before any LLM call

## Data Pipeline

| Source | Type | Description |
|--------|------|-------------|
| `delivery_logs.csv` | CSV | 13 rows across 10 shipments with noisy driver notes, duplicate scans, and multi-row events |
| `customers.db` | SQLite | 12 customer profiles (tier, exception history, service credits) and 6 locker locations |
| `exception_resolution_playbook.pdf` | PDF → ChromaDB | 10-page operations manual chunked into 35 segments for RAG retrieval |
| `ground_truth.csv` | CSV | Hand-labeled expected outcomes for all 13 rows |

## Evaluation Results

| Metric | Score |
|--------|-------|
| **Task Completion Rate** | 90% (9/10) |
| **Exception Classification** | 100% (10/10) |
| **Resolution Action Accuracy** | 90% (9/10) |
| **Communication Tone Accuracy** | 100% (10/10) |
| **Escalation Accuracy** | 87.5% (7/8 applicable cases) |
| **Tool Call Accuracy** | 100% (10/10) |
| **Avg Reasoning Coherence** | 4.6 / 5.0 |
| **Avg End-to-End Latency** | 10.3s |

### Per-Shipment Breakdown

| Shipment | Type | Resolution | Task | Escalation | Coherence |
|----------|------|-----------|------|------------|-----------|
| SHP-001 | Successful delivery (noise) | N/A | ✅ PASS | N/A | 5/5 |
| SHP-002 | VIP multi-attempt + duplicate | RESCHEDULE | ✅ PASS | ✅ PASS | 5/5 |
| SHP-003 | Address not found | RESCHEDULE | ✅ PASS | ❌ FAIL | 4/5 |
| SHP-004 | Damaged fragile (VIP) | REPLACE | ✅ PASS | ✅ PASS | 5/5 |
| SHP-005 | 3rd attempt, locker full | RESCHEDULE | ❌ FAIL | ✅ PASS | 4/5 |
| SHP-006 | Refused delivery | RETURN_TO_SENDER | ✅ PASS | ✅ PASS | 5/5 |
| SHP-007 | Perishable weather delay >4hr | REPLACE | ✅ PASS | ✅ PASS | 5/5 |
| SHP-008 | High exception history | RESCHEDULE | ✅ PASS | ✅ PASS | 4/5 |
| SHP-009 | Severely damaged perishable | REPLACE | ✅ PASS | ✅ PASS | 4/5 |
| SHP-010 | Routine depot scan (noise) | N/A | ✅ PASS | N/A | 5/5 |

### Analysis of Failures

- **SHP-005 (Resolution)**: Ground truth expects `REROUTE_TO_LOCKER`, but the only locker in zip 10003 is FULL. The system chose `RESCHEDULE` — a defensible decision since no eligible locker exists. The ground truth itself notes supervisor intervention is needed.
- **SHP-003 (Escalation)**: False escalation caused by the revision loop safety fallback. The Critic sent the resolution back twice, retries exhausted, and the system conservatively escalated for human review.

## Tech Stack

- **Orchestration**: [LangGraph](https://github.com/langchain-ai/langgraph) for multi-agent workflow with conditional routing
- **LLMs**: GPT-4o-mini (generation), GPT-4o (evaluation/critic)
- **RAG**: ChromaDB vector store + HuggingFace `all-MiniLM-L6-v2` embeddings
- **Structured Output**: Pydantic schemas with model validators for LLM response enforcement
- **Observability**: LangSmith tracing + custom trajectory logging
- **Data**: SQLite, CSV, PDF (via PyPDF + LangChain document loaders)

## Repository Structure

```
├── README.md
├── Project_3_Solution.ipynb          # Complete solution notebook
├── Project_3_Solution.html           # Executed notebook with outputs (submission format)
├── data/
│   ├── delivery_logs.csv             # Delivery status logs (13 rows, 10 shipments)
│   ├── ground_truth.csv              # Hand-labeled expected outcomes
│   ├── customers.db                  # SQLite database (customers + lockers)
│   └── exception_resolution_playbook.pdf  # Operations manual for RAG
└── config.json.example               # Template for API credentials (keys redacted)
```

## Setup & Usage

### Prerequisites
- Python 3.10+
- OpenAI API key (GPT-4o and GPT-4o-mini access)

### Installation

```bash
pip install langchain langchain-openai langgraph langsmith langchain-community \
    langchain-huggingface langchain-chroma langchain-text-splitters \
    pypdf pandas numpy pydantic chromadb sentence-transformers
```

### Configuration

1. Copy `config.json.example` to `config.json`
2. Add your API credentials:
```json
{
    "OPENAI_API_KEY": "your-key-here",
    "OPENAI_API_BASE": "https://api.openai.com/v1",
    "LANGCHAIN_TRACING_V2": "true",
    "LANGCHAIN_API_KEY": "your-langsmith-key",
    "LANGCHAIN_PROJECT": "delivery-exception-handling"
}
```

### Run

Open `Project_3_Solution.ipynb` in Jupyter or Google Colab and execute all cells sequentially.

## Key Takeaways

1. **Multi-agent orchestration outperforms single-model approaches** for complex, multi-step business processes where different stages require different capabilities and access levels.
2. **Deterministic guardrails + LLM reasoning** is more reliable than pure LLM judgment for policy-critical decisions like escalation.
3. **RAG-powered playbook retrieval** enables the system to follow operational procedures without hardcoding every rule, making it adaptable to playbook updates.
4. **Structured output enforcement** with Pydantic validators prevents logically inconsistent LLM outputs at the schema level.
5. **View-based data isolation** provides production-grade PII protection without sacrificing agent capability.

## License

This project was completed as part of the Advanced Agentic AI Solutions program. For academic use only.
