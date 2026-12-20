# Autonomous AI Financial Research & Valuation Agent

A production-oriented multi-agent financial research platform built with **LangGraph**, **FastAPI**, **PostgreSQL (pgvector)**, **Redis**, **scikit-learn**, and **LangFuse**.

Given a company's investor relations portal URL (or local annual/quarterly PDFs), the system automatically:
1. **Discovers & Downloads PDFs** safely from the company portal (annual reports, 10-K/10-Q, investor presentations) with SSRF protection and SHA-256 deduplication.
2. **Parses Financial Tables & Text** using a dual-strategy extractor (`pdfplumber` table geometry + `PyMuPDF` layout fallback) and indexes section-tagged chunks into a vector store for **RAG**.
3. **Extracts All Financial Parameters** across historical years (Income Statement, Cash Flow Statement, Balance Sheet, Margins, ROE/ROA/ROIC, Net Debt, Current Ratio, Debt/Equity) using OpenAI/Anthropic APIs or a deterministic table parser fallback.
4. **Enforces Deterministic Accounting & Grounding Guardrails** (`Assets = Liabilities + Equity`, `Gross Profit <= Revenue`, source-text grounding checks) with an automatic **LangGraph conditional retry loop**.
5. **Summarizes Product Areas & Business Segments** via RAG retrieval over business overview and risk sections.
6. **Forecasts Growth Overview (ML)** using a `scikit-learn` Ridge log-linear trend model with mean-reversion damping and 80% empirical prediction intervals.
7. **Computes Deterministic DCF & Comparable-Company Valuations** (CAPM WACC, 5-year FCFF schedule, Gordon Growth & Exit EBITDA Multiple terminal values, 5x5 WACC × Terminal Growth sensitivity grid, and peer multiples).

## Architecture

```
Portal URL / Local PDFs
        │
        ▼
[1. Portal Collector] ──(Redis TTL cache)──▶ SHA-256 deduped PDFs
        │
        ▼
[2. Document Processor] ──(pdfplumber + PyMuPDF)──▶ PostgreSQL / pgvector RAG
        │
        ▼
[3. Financial Extractor] ◀────(Conditional Retry if Guardrails Fail)────┐
        │                                                               │
        ▼                                                               │
[4. Guardrail Validator] ───────────────────────────────────────────────┘
        │ (PASS)
        ▼
[5. Product & Segment Analyst (RAG)]
        │
        ▼
[6. ML Growth Forecaster + Deterministic DCF & Comps Engine]
        │
        ▼
[7. Report Synthesizer] ──▶ Markdown + JSON Report (PostgreSQL + Redis + LangFuse traces)
```

## Quickstart (Local)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

Run the test suite:
```bash
pytest
```

Run CLI analysis on a portal or local PDF:
```bash
fin-agent analyze --company "Acme Cloud Corp" --ticker ACME --portal-url "https://investors.example.com" --price 42.50
```

Start the FastAPI server:
```bash
fin-agent serve --port 8000
# Open http://localhost:8000/docs
```

## Docker (PostgreSQL + pgvector + Redis + API)

```bash
cp .env.example .env
docker compose up --build
```

## Failure Modes & Guardrails (What Broke & How We Fixed It)

1. **Inconsistent PDF layouts & shifted financial table columns**: `pdfplumber` occasionally misses text in rotated or multi-column PDFs, and LLMs can misalign fiscal year columns.
   - *Fix*: Added a `PyMuPDF` text fallback when `pdfplumber` extracts sparse text (`<40` chars/page) and deterministic accounting identity checks (`Assets == Liabilities + Equity` within 5%, `Gross Profit <= Revenue`) that trigger a LangGraph retry loop with structured error feedback.
2. **Hallucinated numbers entering the DCF**: Even small extraction errors compound into wild valuations.
   - *Fix*: Added source-text numeric grounding checks before DCF execution and isolated all valuation math (CAPM WACC, FCFF, Terminal Value, sensitivity grid) into a purely deterministic Python module with zero LLM arithmetic.
3. **Portal crawler infinite loops & SSRF risks**: Real investor portals contain external redirects, duplicate PDFs under query params, or non-PDF links.
   - *Fix*: Enforced URL scheme/private-IP validation, bounded 1-level subpage following, `%PDF` magic-byte verification, and SHA-256 content deduplication.
