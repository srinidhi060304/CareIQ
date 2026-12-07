# CareIQ — Customer Experience and Order Risk Intelligence Platform

CareIQ is an end-to-end customer experience, order risk scoring, policy-grounded RAG assistant, and human-in-the-loop resolution workflow built for Northlane Retail Co. It monitors in-flight orders across four warehouses (Pune, Chennai, Delhi, Kolkata) and three sales channels (Web, App, Store), flags early complaint risk, answers policy questions strictly from published documents, drafts resolutions, and gates monetary or policy-sensitive commitments behind role-based human approval.

---

## Key Capabilities

- **Data Profiling & Cleaning (`data_pipeline/`)**: Profiles raw extracts for missing values, duplicates, unparseable numbers, out-of-range values, and category spelling variants before cleaning them into `processed/` without losing true escalation signals such as `transit_dwell_hours`.
- **Predictive & NLP Models (`modeling/`)**: Trains and benchmarks candidate models across three tasks:
  - **Escalation Risk Classifier** (7 candidates): Predicts whether an order will raise a complaint within 7 days (`escalation_within_7_days`).
  - **Resolution Time Regressor** (3 candidates): Estimates ticket closure time in hours (`resolution_hours`).
  - **Issue Mode Classifier** (3 candidates): Classifies cleaned free-text customer messages into one of ten catalogued issue modes.
- **Policy Knowledge Base (`knowledge/`)**: Extracts, chunks, embeds, and indexes six policy PDFs (`NRC-RET-004`, `NRC-SHIP-002`, `NRC-WAR-011`, `NRC-FRD-006`, `NRC-CSC-014`, `NRC-PRD-021`) using cosine distance in ChromaDB so every instruction and chatbot answer can be traced to source chunks (`CH####`).
- **Deterministic Tools & Multi-Agent Workflow (`tools/`, `agentic/`)**: Computes risk bands, queue priorities, delivery late-day compensation, cash exposure, and manager-approval rules deterministically in code while six language-model agents plan, analyze, advise, compose, and finalize resolutions with SQLite checkpointing across human review pauses.
- **Grounded Chatbot (`chatbot/`)**: Routes turns across `policy_question`, `order_status`, `complaint`, `small_talk`, and `out_of_scope` using layered rules, classifier confidence, grammar, and optional LLM routing, enforcing strict citations and refusing unsupported queries.
- **REST Service & Dashboard (`api/`, `dashboard/`)**: Exposes endpoints behind role-based access control (`customer`, `associate`, `manager`, `admin`) and serves a Streamlit dashboard backed by the API rather than local rules or direct file reads.
- **Watermark Ingestion (`ingestion/`)**: Advances order-book snapshots in batches and updates the watermark only after successful writes.
- **Evaluation & Runtime Guards (`evaluation/`, `scripts/`)**: Scores retrieval, citations, refusals, routing, memory, and advisory runs (exiting non-zero on missed thresholds) and checks Python 3.9.1 compatibility.

---

## Repository Structure

```text
careiq/
├── config/                  # Global constants, thresholds, mappings, & configuration
├── data/                    # Raw inputs & policy documents (PDFs)
├── data_pipeline/           # Loaders, shared cleaners, quality profiler, feature builder
├── modeling/                # Model bake-offs, registry, & metric evaluation
├── knowledge/               # PDF extraction, chunking, embedder, & Chroma vector store
├── llm/                     # Model client interface (Gemini & Offline deterministic fallbacks)
├── tools/                   # Deterministic order, prediction, & policy retrieval tools
├── agentic/                 # LangGraph state schema, specialist agents, & workflow nodes
├── chatbot/                 # Intent router, memory, RAG answer generator, CareAssistant
├── persistence/             # SQLAlchemy ORM models, database session setup, repositories
├── security/                # Password vault, JWT token auth, RBAC, authority rules
├── api/                     # FastAPI REST service routes & validation schemas
├── ingestion/               # Watermarked batch data ingestion pipeline & scheduler
├── dashboard/               # Streamlit web application & REST API client
├── evaluation/              # Ground-truth evaluation harness & scoring scripts
├── scripts/                 # Syntax checkers & synthetic dataset generation tools
├── tests.py                 # Primary unit & integration test suite
└── tests_regression.py      # Regression test suite
```

---

## Setup & Running Guide

Target Runtime: **Python 3.9.1** | Database: **SQLite**

CareIQ is designed to run completely offline with no network or API keys required when using standard defaults.

### 1. Installation & Environment Configuration
```bash
pip install -r requirements.txt

# (Optional) For high-precision neural embeddings:
# pip install -r requirements-models.txt

cp .env.example .env
```

### 2. Execution Pipeline

Execute the project pipeline in the following sequence:

```bash
# Step 1: Generate datasets & policy documents
python run_data_generation.py

# Step 2: Initialize SQLite database & seed default user roles
python run_database_setup.py

# Step 3: Profile and clean dirty datasets
python run_data_preparation.py

# Step 4: Run model bake-offs and select winning candidates
python run_model_training.py

# Step 5: Chunk and index policy knowledge base into vector storage
python run_knowledge_indexing.py

# Step 6: Launch the REST API service (runs on port 8080 by default)
python run_api_service.py

# Step 7: Launch the CareIQ Streamlit Dashboard
python -m streamlit run run_dashboard.py

# Step 8 (Optional): Run live ingestion feed simulation
python run_ingestion_service.py --fast 1
```

---

## Demo Accounts

Upon running `python run_database_setup.py`, the following demo credentials are created:

| Role | Username | Password | Authority Limit |
| :--- | :--- | :--- | :--- |
| **Customer** | `rohan` | `customer123` | ₹0 |
| **Associate** | `asha` | `associate123` | ₹2,500 |
| **Manager** | `vikram` | `manager123` | ₹10,000 |
| **Admin** | `divya` | `admin123` | ₹25,000 |

---

## Testing & Validation

To execute full model, RAG, and pipeline evaluations:

```bash
# Run Generative & RAG evaluation suite (exits non-zero if quality drops below threshold)
python run_evaluation.py

# Run standard test suite
python -m pytest tests.py -q

# Run regression test suite
python -m pytest tests_regression.py -q

# Check project-wide Python 3.9.1 syntax compatibility
python scripts/check_python39_syntax.py
```
