# Design Spec: README for DevOps Incident Analysis Suite

**Date:** 2026-05-09  
**Status:** Approved

---

## 1. Goal

Write a comprehensive, well-structured README.md for the hackathon project so that both hackathon judges (quick scanning, wow-factor) and developers (setup, architecture, extensibility) are equally served.

---

## 2. Audience

- **Hackathon judges / evaluators:** need to understand what the project does, why it's impressive, and how to run the demo in under 2 minutes of reading.
- **Developers / contributors:** need enough depth to clone, configure, run, and extend the system.

---

## 3. Ordered Section Plan

### Section 1 — Header
- Project title: `DevOps Incident Analysis Suite`
- One-line tagline: *"Upload a production log. Get a Slack alert, JIRA ticket, remediation checklist, and incident narrative — in under 15 seconds."*
- Markdown badges: Python 3.11+, LangGraph, FastAPI, OpenRouter
- 2–3 sentence project description: what it is, what problem it solves, hackathon context

### Section 2 — Architecture
- ASCII pipeline diagram showing 5 nodes + state flow
- Node-by-node breakdown table: Node name | Role | Input | Output
- 5 output artifacts table: Artifact | Format | Description
- Project directory tree (annotated)

### Section 3 — Setup
- Prerequisites list (Python 3.11+, pip, OpenRouter API key)
- Install steps (numbered: clone → pip install → copy .env → configure)
- `.env` variable reference table (var name | default | description)
- Run command with expected output

### Section 4 — Demo
- Step-by-step walkthrough using `sample_logs/incident.log`
- What the 3 embedded issues are (OOMKill on payment-service P1, DB pool exhaustion on order-service P2, image pull failure on notification-service P2)
- Screenshot placeholder note
- Sample output excerpt (summary.txt snippet)

### Section 5 — API Reference
- `POST /analyze` — request formats + full response JSON schema
- `GET /download/{incident_id}` — ZIP download endpoint
- `GET /health` — health check response
- Error response schema

### Section 6 — Extending
- How to add a new LangGraph node (3-step recipe)
- How to swap the LLM model (change LLM_MODEL in .env)
- How to add a new output artifact (add key in formatter.py)

---

## 4. Style Guidelines

- Concise prose — no filler sentences
- Code blocks for all commands and JSON
- Tables for structured info (nodes, artifacts, env vars, API)
- No emojis, no heading decorations
- All technical claims grounded in the actual source code

---

## 5. Non-Goals

- No badges for CI/CD (not set up)
- No contributing guide (hackathon project)
- No changelog
- No Docker instructions (out of scope per design spec)
