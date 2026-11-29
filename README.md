# AI Customer Support Router

An AI-assisted triage tool for support teams. It reads an incoming customer message, then categorizes it, sets a priority, reads sentiment, extracts entities, routes it to a department and drafts a reply for an agent to review. It **suggests**; it never sends replies or makes irreversible decisions.

## Features

- 14-step pipeline: validate, sanitize, LLM analysis, Pydantic validation, routing, save, display
- Structured LLM output (LangChain `with_structured_output`), validated with Pydantic
- Priority based on impact and urgency, **not** angry wording; sentiment is reported separately
- Configurable routing rules (edit in Settings or `backend/routing_rules.json`)
- Rule-based fallback if the AI fails or no key is set. Tickets are clearly labelled "Fallback rules"
- Prompt-injection defence: customer text is delimited as untrusted data, injection patterns force human review
- Dashboard: overview, search, filters (category, priority, sentiment, department, status), pagination, ticket detail, edit status/category/priority/department/reply, copy reply, delete with confirmation
- Analytics computed only from stored tickets
- Responsive layout with a bottom tab bar on mobile

## Architecture

```mermaid
flowchart LR
    UI[React + Vite dashboard] -->|REST /api| API[FastAPI routes]
    API --> SVC[ticket_service]
    SVC --> AI[ai_service pipeline]
    AI -->|structured output| LLM[(LLM provider via LangChain)]
    AI -->|on failure| FB[classification_service fallback rules]
    AI --> RT[routing_service rules]
    SVC --> DB[(SQLite via SQLAlchemy)]
    API --> AN[analytics queries]
    AN --> DB
```

Key decisions: the LLM never picks the department (routing rules do); safety overrides (low confidence, injection patterns) are applied in code after the model responds.

## Tech stack

Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2, SQLite, LangChain (Anthropic or OpenAI), React 18, Vite, Tailwind CSS 3, Recharts, Lucide icons, pytest.

## Setup

### Backend
```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # add LLM_API_KEY; leave empty to run in fallback mode
python -m scripts.seed      # optional: load 9 sample tickets
uvicorn app.main:app --reload
```
API docs: http://localhost:8000/docs

### Frontend
```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173 (proxies /api to :8000)
```

### Environment (`backend/.env`)

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `anthropic`, `openai` or `none` |
| `LLM_MODEL` | Model name for the provider |
| `LLM_API_KEY` | Provider key (never commit) |
| `DATABASE_URL` | Default `sqlite:///./support_router.db` |
| `CORS_ORIGINS` | Comma-separated allowed origins |
| `RATE_LIMIT` | e.g. `30/minute` on ticket creation |
| `CONFIDENCE_REVIEW_THRESHOLD` | Below this, human review is forced |

## API

| Method | Path | Description |
|---|---|---|
| POST | `/api/tickets` | Submit and analyze a ticket (201) |
| GET | `/api/tickets` | List: `search, category, priority (comma list), sentiment, department, status, page, page_size` |
| GET | `/api/tickets/{id}` | Fetch one (404 if missing) |
| PATCH | `/api/tickets/{id}` | Update status, department, category, priority, sentiment, reply, review flag |
| DELETE | `/api/tickets/{id}` | Delete (204) |
| GET | `/api/analytics` | Totals and distributions |
| GET | `/api/health` | Status and whether AI is configured |
| GET | `/api/meta` | Enum values and departments |
| GET/PUT | `/api/routing-rules` | Read or update routing |

Example response from `POST /api/tickets` (abridged):
```json
{
  "id": 1, "category": "Billing & Payments", "priority": "High", "sentiment": "Frustrated",
  "department": "Finance Support", "confidence": 0.92,
  "entities": {"order_id": "ORD-1042", "product": null, "date": null},
  "routing_explanation": "Routed to Finance Support because ...",
  "needs_human_review": true, "processing_mode": "ai"
}
```

## Sample tickets

`backend/app/utils/sample_tickets.py` holds 9 realistic messages: failed payment, account lockout, delayed package, refund chase, app crash, product question, team-wide outage, praise, and a prompt-injection attempt.

## Testing
```bash
cd backend && pytest
```
Covers ticket creation, validation, classification, routing, priority rules, filtering, updates, deletes, analytics, DB operations, and AI-failure fallback (the LLM is mocked; no API key needed).

## Static demo

`docs/demo/support-router.html` is a single-file, rules-only version of the dashboard (no backend, no AI model). Open it in any browser; tickets are kept in localStorage.

## Screenshots

Add screenshots to `docs/` and link them here: dashboard, ticket detail, analytics, mobile view.

## Limitations

- Confidence is the model's own estimate, not measured accuracy.
- Fallback rules are keyword-based and English-only.
- In-memory rate limiting suits one process only.
- No authentication or multi-user roles; add them before real deployment.
- Prompt-injection defences reduce risk but cannot eliminate it, so human review remains essential.
- Customer messages are sent to the configured LLM provider; review your data-handling obligations.

## Future improvements

LangGraph multi-step analysis, an evaluation harness with labelled tickets, auth and agent roles, email/helpdesk integrations, Alembic migrations, PII redaction before LLM calls, multilingual support.
