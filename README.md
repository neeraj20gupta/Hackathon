# DevOps Incident Analysis Suite

> Upload a production log. Get a Slack alert, JIRA ticket, remediation checklist, and incident narrative — in under 15 seconds.

![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-green)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-teal)
![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-orange)

A multi-agent DevOps incident analysis system built for the AI Bootcamp Hackathon. Paste or upload a raw production log file and a 5-node LangGraph pipeline — powered by Claude Sonnet and Gemini Flash via OpenRouter — classifies issues, reasons about severity, maps remediation steps, and generates five production-ready artifacts: a Slack Block Kit message, JIRA ticket, remediation checklist, incident narrative, and a full analysis dump. No real external API calls are made; artifacts are rendered locally and saved to disk.

---

## Architecture

### Pipeline

```
Raw Log
  └─▶ [1] Classifier        → list[Classification]   (issue type, evidence, confidence)
          └─▶ [2] Severity Reasoner  → SeverityResult (P0–P3 per issue + overall)
                  └─▶ [3] Remediation Mapper → list[RemediationPlan] (ordered fix steps)
                          └─▶ [4] Output Formatter  → ArtifactBundle  (5 artifacts)
                                  └─▶ [5] AI Reviewer  → review dict  (score, verdict, flags)
```

### Nodes

| Node | Role | Input | Output |
|------|------|-------|--------|
| **Classifier** | Identifies distinct issues in the log; labels each with an issue type | `raw_log` | `list[Classification]` |
| **Severity Reasoner** | Chain-of-thought triage (P0–P3) per issue + overall severity | `classifications` | `SeverityResult` |
| **Remediation Mapper** | Ordered fix steps grounded in log evidence; includes owner role + runbook slug | `classifications`, `severity` | `list[RemediationPlan]` |
| **Output Formatter** | Renders all 5 artifacts as strings/dicts | full state | `ArtifactBundle` |
| **AI Reviewer** | Peer-reviews the analysis with a separate model; scores and flags issues | full state | `review` dict |

Recognized issue types: `OOM_KILL`, `DB_TIMEOUT`, `DEPLOY_FAILURE`, `AUTH_ERROR`, `DISK_FULL`, `NETWORK_ERROR`, `UNKNOWN`

### Output Artifacts

| Artifact | File | Description |
|----------|------|-------------|
| Incident Summary | `summary.txt` | Plain English 3–5 sentence narrative |
| Slack Card | `slack_card.json` | Slack Block Kit payload ready to POST to a webhook |
| JIRA Ticket | `jira_ticket.json` | JIRA create-issue API payload |
| Remediation Checklist | `checklist.md` | Markdown checklist with interactive checkboxes |
| Full Analysis | `analysis.json` | Complete agent state dump for audit or downstream tooling |

Each run writes all artifacts to `outputs/{incident_id}/` on disk and returns them in the API response.

### Project Structure

```
hackathon/
├── main.py                     # FastAPI app: POST /analyze, GET /download/{id}
├── graph/
│   ├── state.py                # IncidentState TypedDict + Pydantic models
│   ├── pipeline.py             # LangGraph graph assembly
│   └── nodes/
│       ├── classifier.py       # Node 1: issue classification
│       ├── severity.py         # Node 2: P0–P3 severity reasoning
│       ├── remediation.py      # Node 3: fix steps + runbook refs
│       ├── formatter.py        # Node 4: render all 5 artifacts
│       └── reviewer.py         # Node 5: AI peer review
├── llm/
│   └── client.py               # OpenRouter client (OpenAI-compatible)
├── static/
│   └── index.html              # Single-file upload UI + result cards
├── sample_logs/
│   └── incident.log            # Synthetic 3-issue demo log
├── outputs/                    # Per-incident artifact directories (gitignored)
├── .env.example
└── requirements.txt
```

---

## Setup

### Prerequisites

- Python 3.11 or higher
- An [OpenRouter](https://openrouter.ai) API key (free tier works for the demo)

### Install

```bash
git clone <repo-url>
cd hackathon
pip install -r requirements.txt
```

### Configure

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENROUTER_API_KEY` | *(required)* | Your OpenRouter API key (`sk-or-...`) |
| `OPENROUTER_BASE_URL` | `https://openrouter.ai/api/v1` | OpenRouter endpoint (rarely changes) |
| `LLM_MODEL` | `anthropic/claude-sonnet-4-6` | Primary analysis model — any OpenRouter model slug works |
| `REVIEWER_MODEL` | `google/gemini-flash-1.5` | Peer-review model — can be the same as `LLM_MODEL` |

### Run

```bash
uvicorn main:app --reload
```

Open [http://localhost:8000](http://localhost:8000).

Expected output:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [...]
```

Check the health endpoint to confirm the model is loaded:

```bash
curl http://localhost:8000/health
# {"status": "ok", "model": "anthropic/claude-sonnet-4-6"}
```

---

## Demo

### Sample Log

`sample_logs/incident.log` is a synthetic 40-line production log covering three simultaneous incidents:

| Issue | Service | Severity |
|-------|---------|----------|
| OOM Kill (CrashLoopBackOff, 3 restarts) | `payment-service` | P1 |
| DB connection pool exhausted (47 requests waiting, circuit breaker tripped) | `order-service` | P2 |
| Image pull failure (ImagePullBackOff) | `notification-service` | P2 |

### Walkthrough

1. Open [http://localhost:8000](http://localhost:8000)
2. Drag `sample_logs/incident.log` onto the upload zone, or click to pick it. You can also paste raw log text directly into the text area.
3. Click **Analyze** — a step progress bar animates through all 5 agent nodes as they run
4. Results appear as 5 collapsible cards:

| Card | Content |
|------|---------|
| **Incident Summary** | Plain English narrative + color-coded severity badge (P0=red, P1=orange, P2=yellow, P3=green) |
| **Classifications** | Table: Issue Type / Service / Confidence / Evidence lines |
| **Remediation Checklist** | Interactive checkboxes you can tick off live |
| **Slack Card Preview** | Visual replica of the Block Kit message as it would appear in `#incidents` |
| **JIRA Ticket Preview** | Auto-generated ticket with priority badge, labels, and description |

5. Click **Copy raw** on any card to copy the underlying JSON or Markdown
6. Click **Download all artifacts** to get a `.zip` of all 5 files

### Sample Output (`summary.txt`)

```
A simultaneous OOMKill on payment-service (CrashLoopBackOff after 3 restarts within
90 seconds) and PostgreSQL connection pool exhaustion on order-service (47 requests
queued, pool capped at 20, circuit breaker tripped at api-gateway) caused major
production degradation between 07:46–07:48 UTC. A concurrent image pull failure on
notification-service prevented its deployment entirely. Overall severity: P1 — the
payment path is unavailable and order creation is failing for multiple users. Immediate
action: raise payment-service memory limits and roll back the v2.4.1 deployment; flush
idle DB connections on order-service to recover pool capacity.
```

### AI Reviewer Output

After the 4-node analysis pipeline completes, a fifth node — powered by a different model (`REVIEWER_MODEL`) — scores the analysis and flags any issues:

```json
{
  "score": 8.5,
  "verdict": "approved",
  "severity_assessment": "accurate",
  "suggested_severity": null,
  "flags": [],
  "missed_issues": [],
  "strengths": ["All three concurrent issues correctly identified with evidence lines"],
  "reviewer_summary": "Analysis is thorough and well-grounded in the log evidence. Severity calibration is appropriate — P1 for the revenue-critical payment path is correct.",
  "reviewer_model": "google/gemini-flash-1.5"
}
```

---

## API Reference

### POST /analyze

Accepts a log file upload or raw log text. Returns the full artifact bundle.

**Request — file upload:**

```bash
curl -X POST http://localhost:8000/analyze \
  -F "file=@sample_logs/incident.log"
```

**Request — raw text:**

```bash
curl -X POST http://localhost:8000/analyze \
  -F "log_text=2026-05-09T07:46:23Z ERROR payment-service OOMKilled: container exceeded memory limit of 512Mi"
```

**Response:**

```json
{
  "incident_id": "inc-ffd8441a",
  "status": "completed",
  "processing_time_ms": 12400,
  "artifacts": {
    "summary": "...",
    "slack_card": { "blocks": [ "..." ] },
    "jira_ticket": { "fields": { "summary": "...", "priority": { "name": "P1" } } },
    "checklist": "## Remediation Checklist\n- [ ] Raise memory limits on payment-service\n...",
    "analysis": { "incident_id": "inc-ffd8441a", "classifications": [ "..." ] }
  },
  "review": {
    "score": 8.5,
    "verdict": "approved",
    "severity_assessment": "accurate",
    "suggested_severity": null,
    "flags": [],
    "missed_issues": [],
    "strengths": [ "..." ],
    "reviewer_summary": "...",
    "reviewer_model": "google/gemini-flash-1.5"
  }
}
```

**Error response:**

```json
{
  "status": "error",
  "error_code": "EMPTY_LOG",
  "message": "Provide a log file or paste log text."
}
```

Error codes: `EMPTY_LOG` (no input provided or empty), `PIPELINE_ERROR` (LangGraph execution failed)

---

### GET /download/{incident_id}

Returns a `.zip` archive containing all 5 artifact files for the given incident.

```bash
curl http://localhost:8000/download/inc-ffd8441a --output inc-ffd8441a.zip
```

Returns `404` if the incident ID is not found in `outputs/`.

---

### GET /health

```bash
curl http://localhost:8000/health
# {"status": "ok", "model": "anthropic/claude-sonnet-4-6"}
```

---

## Extending

### Add a new LangGraph node

1. Create `graph/nodes/my_node.py` with a single function:

   ```python
   from graph.state import IncidentState

   def my_node(state: IncidentState) -> dict:
       # read from state, return only the keys you're updating
       return {"my_new_key": ...}
   ```

2. Register it in `graph/pipeline.py`:

   ```python
   from graph.nodes.my_node import my_node

   builder.add_node("my_node", my_node)
   builder.add_edge("ai_review", "my_node")   # insert after ai_review
   builder.add_edge("my_node", END)
   ```

3. Add the new state key to `IncidentState` in `graph/state.py`:

   ```python
   class IncidentState(TypedDict):
       ...
       my_new_key: Optional[dict]
   ```

### Swap the LLM model

Change `LLM_MODEL` in `.env` to any model slug available on [OpenRouter](https://openrouter.ai/models). No code changes needed — the client is OpenAI-compatible:

```bash
LLM_MODEL=openai/gpt-4o
LLM_MODEL=meta-llama/llama-3.3-70b-instruct
LLM_MODEL=mistralai/mistral-large
```

To use a different reviewer model, set `REVIEWER_MODEL` independently.

### Add a new output artifact

1. Add a new key to the artifact dict returned by `graph/nodes/formatter.py`
2. Write it to disk in `main.py` alongside the existing artifact files:
   ```python
   (incident_dir / "my_artifact.txt").write_text(artifacts["my_artifact"], encoding="utf-8")
   ```
3. It will automatically appear in the `/download/{incident_id}` ZIP

### Add a new issue type

Update the system prompt in `graph/nodes/classifier.py` to include the new label, and add it to the `issue_type` field comment in `graph/state.py`:

```python
class Classification(BaseModel):
    issue_type: str  # OOM_KILL | DB_TIMEOUT | DEPLOY_FAILURE | AUTH_ERROR | DISK_FULL | NETWORK_ERROR | RATE_LIMIT | UNKNOWN
```

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `fastapi` | 0.115.5 | Web framework + API server |
| `uvicorn` | 0.32.1 | ASGI server |
| `langgraph` | 0.2.53 | Multi-agent pipeline orchestration |
| `langchain-core` | 0.3.25 | LangChain primitives used by LangGraph |
| `openai` | 1.58.1 | OpenRouter client (OpenAI-compatible API) |
| `pydantic` | 2.10.3 | State model validation |
| `python-multipart` | 0.0.20 | Multipart form upload support |
| `python-dotenv` | 1.0.1 | `.env` file loading |

---

## What's Out of Scope (MVP)

- Real Slack / JIRA / PagerDuty API calls — artifacts are rendered locally only
- Authentication or multi-tenancy
- Persistent database storage — artifacts live in `outputs/` on local disk
- Streaming or async job queue
- Docker / cloud deployment
- Multi-file upload
