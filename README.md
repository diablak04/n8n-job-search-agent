# 🤖 AI Job Search Agent — Scraper, Matcher & Auto-Apply

An **autonomous, self-hosted job-hunting agent** built in **n8n**. Every 15 minutes it scrapes
job offers from **7 different sources**, de-duplicates them, scores each one against my CV using a
**local LLM (Ollama)**, and emails me the matched offers with a ready-to-paste application packet.

> Built end-to-end on my own homelab server (Docker + n8n + Ollama + SQLite). No paid APIs required —
> the matching runs on a locally-hosted model.

---

## ✨ What it does

```
                         ┌──────────────────────────────────────────────┐
   Interval (15 min) ──▶ │  SCRAPE 7 SOURCES (parallel HTTP nodes)       │
                         │  JustJoin · NoFluffJobs · Pracuj.pl · LinkedIn│
                         │  RocketJobs · RemoteOK · Useme                │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  MERGE & NORMALISE (JS)                       │
                         │  • unify schema across all sources            │
                         │  • de-dupe against SQLite (stable hash IDs)   │
                         │  • filter by profile keywords + location      │
                         │  • round-robin interleave, cap N offers       │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  LLM MATCHER (Ollama · qwen2.5:7b)            │
                         │  scores each offer 0–100 vs. candidate profile│
                         │  strict rubric → JSON {score, reason, …}      │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  STORE (SQLite)  +  IF score ≥ threshold      │
                         │           ▼                                   │
                         │  READ CV → EMAIL me the offer + prefilled     │
                         │  application data → mark as "sent"            │
                         └──────────────────────────────────────────────┘
```

## 🧠 Key engineering details

- **Multi-source aggregation** — 7 portals behind one pipeline, each with its own API quirks
  (JSON APIs, a POST `infiniteSearch` endpoint, raw-HTML scraping for LinkedIn/Useme, and a local
  proxy micro-service for Pracuj.pl, which blocks bots).
- **Deterministic de-duplication** — stable, hash-based offer IDs persisted in **SQLite** so the same
  job is never processed (or emailed) twice. Old rows auto-expire after 30 days.
- **Local-LLM scoring** — an Ollama `qwen2.5:7b-instruct` model grades each offer against a detailed
  candidate rubric and returns structured JSON. A dedicated parser hardens against malformed LLM
  output (code-fences, partial JSON, missing fields) so a bad generation never breaks the run.
- **Noise reduction before the LLM** — profile + location pre-filters drop irrelevant offers *before*
  they hit the model, saving compute and keeping matches sharp (remote / Silesia / Kraków only).
- **Resilience** — every network node uses `continueRegularOutput` on error, so one dead source
  never kills the pipeline. The LLM node retries up to 3× with back-off.

## 🛠️ Tech stack

`n8n` · `Python` · `Ollama (local LLM)` · `SQLite` · `Docker` · `JavaScript` · `REST APIs` · `Web scraping` · `SMTP / Gmail`

## 📂 Repo contents

| Path | Description |
|------|-------------|
| `workflows/job-agent.json` | The full n8n workflow, importable into any n8n instance |
| `screenshots/` | Screenshots of the workflow canvas and a sample matched-offer email |

## 🚀 Run it yourself

1. Import `workflows/job-agent.json` into n8n (**Workflows → Import from File**).
2. Create the credentials the nodes reference (SQLite, Ollama, SMTP). **No secrets are stored in this
   file** — they are referenced by name only and must be re-created locally.
3. Point `Read CV File` at your own `cv.pdf` and edit the candidate profile inside the
   **LLM Matcher** node to match your own CV.
4. Make sure an Ollama server with `qwen2.5:7b-instruct` is reachable, then activate the workflow.

## 🔒 A note on privacy

This is a sanitised copy for portfolio purposes: personal contact details and all credentials have
been removed/placeholdered. The workflow logic is unchanged.

---

*Built by [Wiktor Makowski](https://www.linkedin.com/in/wiktor4makowski/) · [GitHub](https://github.com/diablak04)*
