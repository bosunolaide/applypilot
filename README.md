<div align="center">

<br/>

# ApplyPilot AI

**Multi-agent job application automation platform**

*Reduce time spent on job applications by up to 85%*

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![Temporal](https://img.shields.io/badge/Temporal-Workflows-black)](https://temporal.io)
[![Azure](https://img.shields.io/badge/Azure-OpenAI%20%7C%20Container%20Apps-0078D4?logo=microsoftazure)](https://azure.microsoft.com)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen)]()

<br/>

> This repository is a public showcase of the ApplyPilot AI Platform.
> The source code is proprietary and not included here.
> It is shared for portfolio and engineering demonstration purposes.

<br/>

</div>

---

## What it does

Most people applying for jobs spend 15–20 hours a week on things that shouldn't take that long — reading through job listings, rewriting the same CV for the fifteenth time, filling in the same form fields, losing track of what they applied to and when.

ApplyPilot automates the mechanical parts of that process while keeping the human in control of the parts that matter.

A user uploads their CV, sets their preferences, and the platform handles the rest: finding relevant jobs, scoring them for fit, tailoring the CV to each role, writing a cover letter, filling the application form, and tracking everything in a pipeline. Before anything is submitted, an AI governance layer evaluates confidence and flags low-quality outputs for human review. Nothing gets sent that the user hasn't approved.

The result is roughly ten applications in the time it used to take to do one properly.

---

## The engineering problem

Automating a multi-step job application is harder than it looks. You need:

- A way to search job listings across multiple platforms reliably, at scale, without getting blocked
- An AI pipeline that tailors content to each specific role rather than producing generic output
- A mechanism to detect when the AI has hallucinated — invented a skill, fabricated a company, made a claim that isn't in the source CV
- A workflow engine that doesn't lose progress if a worker crashes halfway through a five-minute pipeline
- Human review built into the flow, not bolted on as an afterthought
- An LLM setup that doesn't go down when one provider has an outage

Each of these is solvable independently. Making them work together reliably in production is the actual challenge this project addresses.

---

## Architecture

The platform is built around a **six-agent pipeline** orchestrated by **Temporal durable workflows**.

```
User triggers workflow
        │
        ▼
  [Search Agent]
  Discovers relevant jobs across
  LinkedIn, Indeed, Reed
        │
        ▼
  [Resume Agent]
  Tailors CV to each job —
  rewrites summary, injects
  ATS keywords, restructures bullets
        │
        ▼
  [Cover Letter Agent]
  Generates role-specific
  cover letter
        │
        ▼
  [Evaluation Agent]
  Scores ATS fit, detects
  hallucinations, assigns
  confidence score
        │
        ▼
  Governance decision
  ┌─────────────┐     ┌───────────────────┐
  │ Auto-approve│     │ Human review queue│
  │ confidence  │     │ (low confidence,  │
  │ ≥ 0.92,     │     │  hallucination,   │
  │ ATS ≥ 50,   │     │  policy trigger)  │
  │ clean check │     └─────────┬─────────┘
  └──────┬──────┘               │
         │            Reviewer approves
         │                      │
         └──────────┬───────────┘
                    ▼
         [Application Agent]
         Playwright fills and
         submits the form
                    │
                    ▼
         [Interview Prep Agent]
         Generates prep pack
         for this specific role
```

Each box is a separate agent. Each agent is a Temporal activity. Every result is checkpointed — if the worker crashes between steps, the workflow resumes from where it stopped, not from the beginning.

---

## Key engineering decisions

### Temporal for workflow orchestration

The application pipeline takes 2–5 minutes and involves six external calls — LLM APIs, Playwright browser sessions, database writes, and optionally a human pause. Standard async task queues lose state on restart. Temporal checkpoints every activity result to its database, meaning a worker crash mid-pipeline results in a resume, not a retry from zero.

Human approval is implemented as a **Temporal signal** — the workflow pauses and waits for an external event (the reviewer's decision in the UI), then resumes. This is durable: the signal is stored, so even a server restart doesn't lose a pending approval.

### Multi-provider AI gateway with circuit breaker

Azure OpenAI is the primary provider, but availability is never guaranteed. The gateway implements automatic fallback across Azure OpenAI → OpenAI → Anthropic → Gemini → OpenRouter → Ollama, with a circuit breaker per provider. If Azure OpenAI starts failing, the circuit opens and subsequent requests route to OpenAI automatically, then close again after a recovery window.

Every LLM call goes through the same gateway interface regardless of provider, so agents don't need to know which model they're talking to. Cost tracking, token counting, response caching, and Langfuse tracing happen at the gateway layer.

### Hallucination detection

The EvaluationAgent checks every piece of AI-generated content against the source CV before anything reaches the governance decision. If the resume agent claims the user speaks Mandarin and the CV doesn't mention Mandarin, that's flagged. If the cover letter references a company the user never worked at, that's flagged.

Minor hallucinations trigger human review. Major hallucinations are a hard block — the application is rejected by the governance engine regardless of confidence score, and it goes in the audit trail.

### Governance as a first-class system

Governance isn't a checkbox. It's a configurable policy engine with 12 rules (confidence thresholds, ATS minimums, blocked companies, cost limits, hallucination policy), a priority-ordered human review queue, structured explainability for every AI decision, and an immutable append-only audit trail.

Every automated decision and every human override is logged with full context — what the AI output was, what policy evaluated it, what the confidence score was, what the reviewer decided. Nothing is ephemeral.

### PBKDF2 over bcrypt

passlib's bcrypt handler crashes on Python 3.12 during backend detection. Rather than pin to Python 3.11 indefinitely, the auth service uses `hashlib.pbkdf2_hmac` with SHA-256 and 260,000 iterations — stdlib only, zero external dependencies, meets OWASP's current recommendation, and works on any Python version.

---

## Feature set

**Core pipeline**
- Multi-platform job search (LinkedIn, Indeed, Reed) with configurable filters
- AI job scoring against career profile — match score, ATS fit, salary alignment
- Per-application CV tailoring with ATS keyword optimisation
- Cover letter generation
- Application form autofill via Playwright browser automation
- Interview prep pack generation per role

**Career intelligence**
- Multiple career profiles — different CVs, skills, and preferences for different career directions (e.g. Data Scientist and ML Engineer simultaneously)
- Kanban application pipeline — Applied through Offer with drag-and-drop stage management
- Interview round tracking with question logging and outcome recording
- Offer management with side-by-side comparison and salary benchmarking
- UK salary intelligence — percentile data from scraped job listings and curated baseline dataset
- Skill gap analysis against job listing frequency data
- AI-generated career roadmap with milestones and learning resources
- AI Career Agent — persistent advisor with memory of goals, history, visa constraints, and application outcomes

**Platform**
- Role-based access (Applicant / Admin / Super Admin)
- Approval queue with SLA tracking, bulk actions, and Temporal workflow signalling
- Policy engine configurable at runtime without restart
- Full audit trail queryable by workflow, application, or action type
- Prometheus metrics, Grafana dashboards, Langfuse LLM tracing, OpenTelemetry, Sentry
- Redis-backed rate limiting shared across container replicas

---

## Production stack

| Layer | Technology |
|---|---|
| API | FastAPI 0.111, Python 3.11 |
| Workflows | Temporal Python SDK 1.7 |
| AI gateway | LiteLLM with Azure OpenAI (primary) |
| Browser automation | Playwright + Chromium |
| Database | PostgreSQL 16 (Azure Flexible Server) |
| Cache / rate limits | Redis 7 (Azure Managed Redis) |
| CV parsing | PyMuPDF + Azure Document Intelligence |
| Hosting | Azure Container Apps (API + worker) |
| Workflow server | Azure Container Instances |
| Secrets | Azure Key Vault |
| LLM observability | Langfuse |
| Metrics | Prometheus + Grafana |
| Tracing | OpenTelemetry |
| Error tracking | Sentry |
| CI/CD | GitHub Actions + Azure DevOps |

---

## Deployment

The platform runs on Azure Container Apps — two containers (API and Temporal worker) sharing a PostgreSQL database and Redis cache. Temporal runs on Azure Container Instances.

CI/CD pipelines for both GitHub Actions and Azure DevOps implement the same pattern: test → build → push to ACR with SHA tag → deploy both containers → health check with 12 retries → automatic rollback to previous image on failure.

Estimated running cost on Azure pay-as-you-go: **~£75/month** (light usage).

---

## What this demonstrates

This was built as a solo production system to demonstrate:

- End-to-end agentic AI architecture — not a demo, a deployed multi-agent pipeline with real error handling
- Enterprise-grade reliability patterns — durable workflows, circuit breakers, retry policies, human-in-the-loop
- Production observability — every LLM call traced, every metric scraped, every error captured
- Governance thinking — the platform considers what happens when the AI is wrong, not just when it's right
- Azure-native deployment — Container Apps, Key Vault, Azure OpenAI, Document Intelligence, Blob Storage
- Full-stack ownership — FastAPI backend, Jinja2 frontend, CI/CD, infrastructure scripting

The codebase is approximately 8,000 lines of Python across 60+ modules, built across six phases over several months.

---

## Status

Deployed and running. Actively developed.

---

<div align="center">
  <sub>Built solo · Python 3.11 · FastAPI · Temporal · Azure · Not open source</sub>
</div>
