# ecomOS — Grounded E-Commerce Intelligence Layer

**A local-first knowledge ingestion, conditional retrieval, and agent-evaluation engine** that converts 290+ raw e-commerce playbooks into traceable, condition-scoped knowledge cards — paired with a read-only local Meta Ad Gallery.

[![Python](https://img.shields.io/badge/Python-3.11%2B-111111?style=flat-square)](#quick-start)
[![Corpus](https://img.shields.io/badge/Corpus-293%20Snapshotted%20Sources-0A66C2?style=flat-square)](#what-is-implemented)
[![Evals](https://img.shields.io/badge/Evals-No--Library%20vs.%20Raw%20vs.%20Reviewed%20Cards-15803D?style=flat-square)](#evaluation--benchmarks)

---

## What It Does

Instead of stuffing raw playbooks into a prompt or relying on ungrounded RAG, `ecomOS` structures domain knowledge into **versioned, evidence-linked cards** with explicit scope conditions and invalidation rules:

1. **Immutable Ingestion & Provenance:** Parses DOCX, TXT, and Markdown sources (including tables and media inventories) with stable source IDs, exact quote verification, and snapshot hashing.
2. **Conditional & Scoped Retrieval:** Evaluates structured `AND`/`OR`/`NOT`, numeric range, and strict-equality conditions against known brand facts — keeping missing facts explicitly `unknown` rather than guessing.
3. **Bounded Context Packets:** Builds token-budgeted packets (`scripts/search_library.py`) usable by both frontier and economical runtime models.
4. **Controlled Evaluation & Cost Guardrails:** Compares agent outputs across *no library* vs. *raw excerpts* vs. *reviewed knowledge packets*, with opt-in `--execute` flags and persistent spend caps.
5. **Read-Only Meta Ad Gallery (`meta_gallery/`):** Separate local viewer for inspecting top ads by spend across formats (image, video, carousel, catalog, flexible).

---

## Quick Start

Requires **Python 3.11+** (core store uses the Python standard library; Drive/model scripts use `requests`, `google-auth`, `cryptography`, and `tiktoken`):

```bash
# Run unit tests (synthetic fixtures only)
python -m unittest discover -s tests -v

# Estimate ingestion/extraction token cost
python -m intelligence.cli estimate --sources 350 --raw-tokens 30000 --batch

# Ingest a local playbook document into git-ignored data/
python -m intelligence.cli ingest-local path/to/source.docx --source-id stable-id --scope global

# Build/refresh semantic search and retrieve a bounded context packet
python scripts/library_embeddings.py
python scripts/search_library.py "your task" --brand-context "known facts"
```

**Launch the read-only Meta Ad Gallery:**
```bash
python -m meta_gallery.server --prefetch-images
python -m meta_gallery.server   # Opens at http://127.0.0.1:8765
```

---

## What Is Implemented

- **Parsing & Provenance:** DOCX/TXT/Markdown parsing, table extraction, immutable source snapshots, evidence locators, exact quote checks, and source-origin labels.
- **Governance & Lifecycle:** Explicit source-use review, card approval gates (`Store.review_source`, `Store.classify_origin`, `Store.add_card`, `Store.approve_card`), expiry, and automatic source-change invalidation.
- **Condition Engine:** `AND`/`OR`/`NOT`, numeric ranges, strict equality, dependency resolution, and unknown-fact handling during context packing.
- **V2 Knowledge Units:** Field-level evidence distinguishing actions, principles, examples, and warnings with snapshot-checked local staging (`scripts/stage_units.py`).
- **Spend & Calibration Controls:** Explicit opt-in `--execute` model runners, persistent spending reservations, and reproducible cost scenarios.

---

## Evaluation & Benchmarks

The repo preserves full offline inspection scripts and calibration readouts comparing retrieval strategies and model tradeoffs:

```bash
python scripts/catalog_sources.py
python scripts/stage_units.py
python scripts/plan_continuations.py
python scripts/summarize_agent_eval.py
```

| Document | Focus |
|---|---|
| [LIBRARY_WORKFLOW.md](LIBRARY_WORKFLOW.md) | Active text-only knowledge card and semantic retrieval workflow |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Core data model, storage, and retrieval architecture |
| [QUALITY_STANDARD.md](QUALITY_STANDARD.md) | Current evaluation gates and quality criteria |
| [AGENT_EVALUATION_REVIEW.md](AGENT_EVALUATION_REVIEW.md) | Six-scenario comparison (no library vs. raw excerpts vs. reviewed cards) |
| [V2_EVALUATION_RESULTS.md](V2_EVALUATION_RESULTS.md) | V2 extraction counts, mixed-provider fallback, costs, and limits |
| [MODEL_TRADEOFFS.md](MODEL_TRADEOFFS.md) | Frontier vs. economical model performance and cost tradeoffs |
| [META_GALLERY_STATUS.md](META_GALLERY_STATUS.md) | Read-only Meta Ad Gallery setup and reporting boundaries |

---

## Scope & Data Hygiene

- **Code vs. Private Corpus:** Code, schemas, prompts, eval harnesses, and synthetic tests live in git. Source documents, private cards, API keys, and brand data stay in git-ignored local storage (`data/`, `.env`).
- **Honest Boundaries:** This is a single-user local intelligence and eval foundation — not a multi-tenant hosted SaaS. Continuous Drive reconciliation, hosted tenant auth/RLS, and independent semantic entailment checks remain out of scope for this local baseline.
